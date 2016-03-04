#Introduction
In order to make the most of the SCA logic brick system, the network system may be interacted with to/from the message layer. This is to ensure that controllers may be used without python code, and existing logic brick systems can be used with minimal changes. 

The message layer leverages two different forms of message, according to their prefixes

##Unique Prefixes
Unique prefixes require that the object sending the message is a network object instance.

Example usage - "RPC_SendPos"

![Example RPC call](RPC_screen.PNG)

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
