Once the add-on has been installed (see the [[Installation Guide]]), a few steps are required for your game to get started.

1. Setup network options in one scene. 
1. Setup netmode-selection options (to choose server or client)
1. Setup client-connection logic to connect to server
1. Setup player-spawning logic on server
1. Setup client-side controls on client

# Network Options
The network options are configured from the scene settings panel in the properties window. It doesn't matter which scene is configured, only that one scene is. Here you choose the server port, update frequency and metrics update interval.

# Netmode Selection
The netmode for the system is chosen using the [message API](Message-Interface). Once this message is sent, the system is ready to run over the network

# Client Connection Logic
When the client starts up, it should try to connect to a particular server. This is done by sending the connection message (see the [message API](Message-Interface)). NB, this can't be done from the Python sendMessage() API unless it is correctly prefixed using tools in the messages module.

# Player Spawning Logic
When a client connects to the server, it broadcasts a `PAWN?` message to every scene. The first scene to respond with the `NEW_PAWN=` message is the home scene of the new player. The same object that sends this message can then configure the new player with the `NEW_PAWN->` message (see the [message API](Message-Interface)).

# Client Side Controls
The client should define some movement systems that only run for non-simulated client states. If the movement state is simulated, then other clients would be able to move your player locally (not on the server).
The network attributes for the position data that is sent to the server (by rpc) should not be replicated back to the same player. Ensure that the object's network mode is `AUTONOMOUS_PROXY` and it doesn't allow replication of physics back to the owner.