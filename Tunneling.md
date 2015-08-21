## Tunneling Problem
Tunneling itself is fairly simple - but reacting to messages from the gateway is a total mess, because the order of incoming packets is not predictable. Two common approaches have the ability to solve this problem.

### Worker Thread
Have a worker thread handle sending and receiving messages. Directives are dispatched to the worker thread, which in turn takes care of a successful delivery. Additionally, it processes incoming packets to make sure the connection stays alive. Messages with meaningful contents (e.g. L_Data frames) are propagated to the main thread.

### Event Loops
A single thread runs an event loop. Handlers are activated on read and write events on the tunneling socket. These handlers implement the protocol: sending tunnel request, receiving tunnel request and keeping the connection alive. The user is informed about state changes and incoming data frames using callbacks.

## Tunneling Client
The tunneling client provided by `knxclient` does not solve any of these problems. It merely implements the tunneling protocol and lets you decide which way you would like to use the tunneling client.