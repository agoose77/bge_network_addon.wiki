#Introduction
RPC Calls are implemented as a notification message and a state copying operation (of game properties) between a server and client network objects. Whether either peer is able to replicate a function call on a remote peer depends upon a few parameters:

![UI RPC interface](RPC_main.PNG)

* Netmode (target) - if the executing peer's netmode is equal to the target netmode, it will try to invoke the function call locally (see later conditions) otherwise it will request the remote peer to invoke the function call
* Reliable - if the function call is dropped by the network, will the source peer attempt to resend the call
* Network Role:
    1. Simulated - if the executing peer has a network role of SIMULATED_PROXY, this parameter must be enabled to permit execution of the function
    2. Autonomous Proxy - if the executing peer has a network role of AUTONOMOUS_PROXY, it will be permitted to invoke the function call if the above conditions have been met, otherwise it will fall back to a simulated proxy (and hence the above condition now applies)