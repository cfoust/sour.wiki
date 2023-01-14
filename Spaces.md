<img width="524" alt="image" src="https://user-images.githubusercontent.com/4588553/212498375-0fe57c31-2938-466d-88cd-e219b2eea527.png">

Spaces are locations in a Sour instance that players can visit at any time. Conceptually, they are like Sauerbraten game servers that are always "running" and always available for players to join. If several players join the same space, they will see each other and be able to interact. Gameplay in a space proceeds according to that space's rules, which for now is just coop edit.

## User-owned spaces

Every Sour player is given a space of their own that they can edit to suit their preferences. Edits that players make are stored in the Sour instance and immediately available to any player who joins; there is no longer any need to do `/getmap` and `/sendmap`. To avoid griefing, by default only the owner of a space is able to make edits, but they can optionally (and temporarily) allow other connected players to edit their space, too.

There are various commands available only to the owner of a space:
* `#edit` Toggle "open edit" mode, which allows players other than yourself to edit the space for the current play session.
* `#alias [description]` Set the `serverdesc` for the space. This appears in the first line of the scoreboard when users press `TAB`.
* `#desc [description]` Set the `serverdesc` for the space. This appears in the first line of the scoreboard when users press `TAB`.