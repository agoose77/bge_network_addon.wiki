#Introduction
In order to make the most of the SCA logic brick system, the network system may be interacted with to/from the message layer. This is to ensure that controllers may be used without python code, and existing logic brick systems can be used with minimal changes. 

The message layer leverages two different forms of message, according to their prefixes

##Unique Prefixes
Unique prefixes require that the object sending the message is a network object instance.

Example usage - "RPC_SendPos"

![Example RPC call](RPC_screen.PNG)

* CONTROLLER_ASSIGN - requests that the current pending connection is assigned a Pawn object with the name following the subject prefix
* CONTROLLER_REASSIGN - requests that the current network object (pawn) that belongs to a controller is replaced with an object given by the name following the subject prefix
* ON_INIT - directed message which is forwarded to the replacement (or new) pawn instance (either from CONTROLLER_ASSIGN or CONTROLLER_REASSIGN), used for initialisation / copying state from current pawn
* RPC - requests / notifies of an RPC call invocation
* NOTIFY - notifies that a network parameter has been updated. May be replaced with a property-changed sensor, but will ignore client-side property changes (which should rarely occur)
* SIGNAL - notifies of the invocation of a context network signal
* GLOBAL_SIGNAL - notifies of the invocation of a global network signal
* CALL - calls a method on the bound network object

##General Prefixes
* SET_NETMODE - initialises the network system with the named netmode {"server", "client}. No network logic is run until this is sent
* CONTROLLER_REQUEST - notifies that a new connection controller object requires a pawn instance (see CONTROLLER_ASSIGN or CONTROLLER_REASSIGN)