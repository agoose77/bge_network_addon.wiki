#Introduction
RPC Calls are implemented as a notification message and a state copying operation (of game properties) between a server and client network objects. Whether either peer is able to replicate a function call on a remote peer depends upon a few parameters:

![UI RPC interface](RPC_main.PNG)

# Configuration
    1. Netmode (**target**) - if the caller has the same netmode as the target, it will try to invoke the function call locally (see later conditions) otherwise it will request the remote peer to invoke the function call
    2. Reliable - if the function call is dropped by the network, will the source peer attempt to resend the call?
    3. Simulated - if the client has a network role of SIMULATED_PROXY, the RPC must be simulated to allow the function call to either be sent from or executed on the client.