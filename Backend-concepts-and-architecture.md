![2023-02-21_13 57 40_xmwhub_coop-edit](https://user-images.githubusercontent.com/4588553/220434946-c10a8e42-6f28-43c1-ab1e-0b85f8e80337.png)

This document outlines the high-level architecture and concepts you'll need in order to contribute to Sour's backend. As the page title implies, it ignores the web-based version of Saurbraten that Sour is typically known for. Sour is not just a web port of Cube 2: Sauerbraten. It also includes a next-generation Sauerbraten server that brings modern functionality to the game such as ranked matchmaking, persistent player-created content, Discord authentication, and downloading assets to vanilla (meaning: unmodified) Sauerbraten clients.

All of Sour's services (the frontend, the cluster, the proxy) are collectively known as a **Sour instance**.

### The Cluster

The **cluster** refers to the monolith backend, [written in Go](https://github.com/cfoust/sour/tree/main/services/go/svc/cluster), that has a few primary roles:
* Accept connections from clients both via ENet (desktop) and WebSockets (web)
* Orchestrates Sauerbraten game servers
* Store and retrieve user state
* Provides access to locations in the Sourverse known as **spaces**

#### Game servers

The cluster can start and stop Sauerbraten game servers and proxy traffic to them on demand. In effect, the cluster acts as a **Sauerbraten server multiplexer**, in that to a game client it appears as one "server" but actually gives access to arbitrarily many game servers. This is easily the most counterintuitive aspect of Sour. Check out the basic system diagram below:

<img width="864" alt="image" src="https://user-images.githubusercontent.com/4588553/220440950-264add3b-32a5-4e5c-950a-581c28d2ab2f.png">

The Sour cluster starts servers and assigns them a "location", really just a short string like `lobby`. (More on that later.) Connections can come from either ENet or via WebSockets and packets sent on that connection are forwarded to the game server the user is actually connected to, otherwise known as their "location". Importantly, there is no way for the game server to know the difference.

The cluster is named that way because of its similarity to [a Kubernetes cluster](https://kubernetes.io/docs/concepts/).

#### Ingress and servers
Ingress is one of the most important functions of the cluster. It allows web clients and desktop clients to play together on Sour servers by abstracting away the differences between the two.


