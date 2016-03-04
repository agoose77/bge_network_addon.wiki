#Introduction
In order to make the most of the SCA logic brick system, the network system may be interacted with to/from the message layer. However, although these messages _could_ be handled by a message listener (as in older versions), the one-frame delay that is caused by this arrangement creates problems for certain features. 

Consequently, the message interface for the network addon now uses special controllers and the message sensor/actuator.

To receive a network message (see below), only a message sensor with the appropriate subject is needed.
To send a network message (also see below), both a Python module controller **and** a message actuator are needed.

## Network message controller paths
* multiplayer.AND
* multiplayer.NAND
* multiplayer.OR
* multiplayer.XOR
* multiplayer.NOR
* mutliplayer.XNOR
* multiplayer.EXPRESSION("some_expression")

### `multiplayer.EXPRESSION("some_expression")`
The expression controller is a special controller that uses a little hack to pass arguments from the module path.
An example module path - `multiplayer.EXPRESSION("some_prop > 1")`.

The speech marks are required, or the expression will fail, and any valid Python expression may be used. The game-object's properties are available in the evaluation namespace.

# Message types
The message layer leverages different forms of message, according to their prefixes

## Scene messages
`SCENE->` - Send / receive messages in the current scene. 
Example subject `SCENE->some_message_type`.

`NEW_PAWN=` - Assign new connection (player) with a pawn.
Example subject `NEW_PAWN=Suzanne`

`NEW_PAWN->` - Send message to newly created / reassigned pawn.
Example subject `NEW_PAWN->set_red_team`

## Global messages (across scenes)
`NETMODE=` - Setup network system with particular netmode.
Example subject `NETMODE=server`

`CONNECT::` - Request connection of client to server.
Example subject `CONNECT::localhost@1200`

`PAWN?` - Notification for new player connected

## Network object messages (only network objects can send/receive them)
`@` - Invoke / Receive rpc call.
Example subject `@some_rpc_name`

`!` - Notification of network attribute received. 
Example subject `!some_attr_name`

`SELF->` - Send / receive messages for the current network object (replicable).
Example subject `SELF->some_message_type`

`#` - Invoke a template method.
Example subject `#some_func_name`

`CHANGE_PAWN::` - Delete this pawn and add another pawn
Example subject `CHANGE_PAWN::Suzanne_2`
