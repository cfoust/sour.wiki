![2023-02-21_13 57 40_xmwhub_coop-edit](https://user-images.githubusercontent.com/4588553/220434946-c10a8e42-6f28-43c1-ab1e-0b85f8e80337.png)

This document outlines the high-level architecture and concepts you'll need in order to contribute to Sour's backend. As the page title implies, it ignores the web-based version of Saurbraten that Sour is typically known for. Sour is not just a web port of Cube 2: Sauerbraten. It also includes a next-generation Sauerbraten server that brings modern functionality to the game such as ranked matchmaking, persistent player-created content, Discord authentication, and downloading assets to vanilla (meaning: unmodified) Sauerbraten clients.

All of Sour's services (the frontend, the cluster, the proxy) are collectively known as a **Sour instance**.

### The cluster

The **cluster** refers to the monolith backend, [written in Go](https://github.com/cfoust/sour/tree/main/services/go/svc/cluster), that has a few primary roles:
* Accept connections from clients both via ENet (desktop) and WebSockets (web)
* Orchestrates Sauerbraten game servers
* Store and retrieve user state
* Provides access to locations in the Sourverse known as **spaces**

#### Game servers and ingress

The cluster can start and stop Sauerbraten game servers and proxy traffic to them on demand. In effect, the cluster acts as a **Sauerbraten server multiplexer**, in that to a game client it appears as one "server" but actually gives access to arbitrarily many game servers. This is easily the most counterintuitive aspect of Sour. Check out the basic system diagram below:

<img width="864" alt="image" src="https://user-images.githubusercontent.com/4588553/220440950-264add3b-32a5-4e5c-950a-581c28d2ab2f.png">

The Sour cluster starts game servers (in our case, a heavily modified version of [QServ](https://github.com/deathstar/QServCollect)) and defines a Go API for moving users between them programmatically. Connections can come from either ENet or via WebSockets and packets sent on that connection are forwarded to the game server the user is actually connected to.

An important caveat is that the game servers Sour runs _are not connected to the network._ The cluster starts them as separate processes and communicates with them over [Unix domain sockets](https://en.wikipedia.org/wiki/Unix_domain_socket). Indeed, the network-facing functionality of the game servers is completely disabled. The Sour cluster defines [a simple protocol](https://github.com/cfoust/sour/blob/main/services/go/svc/cluster/servers/qserv/engine/server.cpp#L894) by which it can send packets to the server on the user's behalf, receive packets to send to clients, issue server commands (including setting variables), and ensure the server is healthy.

Sour can automatically migrate users to a new game server if their current one becomes unhealthy. The "health" of a game server refers to whether it is successfully running its event processing loop or not. QServ was not known for being a particularly stable project, but unfortunately for me it was the server code I was the most familiar with when I first started working on Sour. Occasionally, the game servers crash. The cluster can detect this when it occurs and start a new one with the same configuration automatically. (Note: This is similar to how [a Kubernetes cluster](https://kubernetes.io/docs/concepts/) functions, which is why the "cluster" is called what it is.)

#### Users

Most of the complexity in the cluster relates to defining tidy APIs for intercepting messages from users, moving them between game servers, and allowing them to make changes to cluster state while providing a seamless gameplay experience. The cluster is able to arbitrarily record, change, and forward messages it receives from the user and messages the server sends in reply. This lets it define advanced functionality without making changes to the game server.

The cluster does define mechanisms for identifying users regardless of whether they connect via the web or via the desktop game. It only stores state for users who are logged in with Discord authentication, however:
* The user's ELO ranking for any of the matchmaking modes the cluster has defined
* The user's "home" space and the state of its map (more on spaces in a subsequent section)
* A token used to make requests to the Discord API on the user's behalf (really just to fetch their avatar)

For debugging purposes, the cluster records user sessions in their entirety including all messages received from and sent to the client.

### The Sourverse

The foundation of the Sourverse is the **space**, which is a location that the user can visit. The most important defining characteristics of a space are as follows:
* A name that the user can use to go to the space using the `#go` command e.g. `#go lobby`
* A configuration for the game server that the space should run on
* [optional] A persistent, but editable, map that is associated with the space

There are two main kinds of spaces: *preset spaces* and *user spaces*.