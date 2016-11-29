This section will contain two part of the project. The first one will be for a discussion between two peers. The second one will explain how we will develop the first part for create a connection between six peers for some particular step of the connection of a peer.

## Discussion between two peers

Two peers discuss when one peer send a specific object to an other peer. This object is a request but can have many different type. In our case, we created a discussion between two peer via resilient-type request.

## Discussion between six peers

When a peer start his connection, he will sens his id for showing his connection. With this id, we can send a resilient-type request to connect the first peer with others connected peers. So, we created this request and send them to the connected peers with a limit of five peers.
