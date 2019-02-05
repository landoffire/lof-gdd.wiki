# Server Architecture

## Basic Concerns

### Resource Consumption

Probably more resource hungry than tmwA — this isn’t for certain, but generally C++ can be quite a bit faster and lighter than Python. Beyond the language difference, the game server is going to be doing more complex stuff.

### Hosting

Digital Ocean is currently (April 2018) the most competitively priced option with the features we need.

## Approach 1: Sharding

### Overview

Sharding support could help quite a bit with the resource consumption issue. Sharding allows running the game server in multiple discrete segments. To explain using tmwA-LoF, it’d be like having Hurnscald on one server and Tulimshar on another, passing the players back and forth as they move from location to location. You have to be careful to pick good spots to pass players off so that you don’t have annoying waits in awkward places. EVE Online handles this by having jump sequences each time you go from system to system, but we’d want to have it more on a regional basis. Things like private messages and global messages would be handled by a more mono-purpose server.

### Architecture

AuthServer — The gateway to the system; probably there’d only be one.
ChatServer — Handles long-distance player communication.
GameServer — The sharded portion; handles all local events.

## Approach 2: Dynamic Instancing

### Reasoning

The sharding strategy described in the first approach has a number of merits, but it also has shortcomings. It's non-transparent, doesn't handle hotspots well, and doesn't provide for simultaneous questing, a concern if we want to do things with a complexity like tmwA's Illia— that party quest could only be run by one group at a time, an approach unacceptable in a PPORPG. 

Dynamic Instancing solves both problems together. By allowing maps to be handled by multiple instances, it is possible both to divide the population of a hub map according to traffic and to hide quest-takers and their foes from one another.

### Demands

Dynamic instancing requires transparent transitions. Entering a quest instance will often take place during an NPC interaction rather than a map change, and thus must be quick and subtle. It would be wise to prioritize quest instancing on the same machine if not the same process as the parent instance. Instance changes must be managed carefully so that leaving a map briefly does not cause monsters and loot to be orphaned.

### Architecture

Within this approach are several distinct divisions. At the highest level are *worlds*. These are unique, un-associated nodes, with their own logins, users, content, and owners. Each world comprises an AuthServer, for managing accounts and player authentication; a ChatServer, for handling global communications both real-time and persistent; a WorldServer, for managing the global game state, driving economy, and managing all other servers without needing to be exposed to players; and finally, a set of GameServers, individual processes exposing instances to the WorldServer and to the players inhabiting them.