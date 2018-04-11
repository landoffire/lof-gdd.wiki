## Resource Consumption

Probably more resource hungry than tmwA — this isn’t for certain, but generally C++ can be quite a bit faster and lighter than Python. Beyond the language difference, the game server is going to be doing more complex stuff.

## Sharding

Sharding support could help quite a bit with the resource consumption issue. Sharding allows running the game server in multiple discrete segments. To explain using tmwA-LoF, it’d be like having Hurnscald on one server and Tulimshar on another, passing the players back and forth as they move from location to location. You have to be careful to pick good spots to pass players off so that you don’t have annoying waits in awkward places. EVE Online handles this by having jump sequences each time you go from system to system, but we’d want to have it more on a regional basis. Things like private messages and global messages would be handled by a more mono-purpose server.

## Hosting

~~To start with, a solution like tmwA-LoF’s SpeedyKVM should suffice. However, if the game grows enough to require sharding and more server space, we should consider moving to a solution like AWS; SpeedyKVM VPSes cannot be resized. But remember that AWS is expensive! Digital Ocean might be a better option for going big, and still offers the ability to get sub-millisecond communication between the servers.~~

Digital Ocean is currently (April 2018) the most competitively priced option with the features we need.

## Architecture

AuthServer — The gateway to the system; probably there’d only be one.
ChatServer — Handles long-distance player communication.
GameServer — The sharded portion; handles all local events.
