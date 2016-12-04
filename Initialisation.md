We created JxtaResilientService, shared between the whole network, in which we will publish our presence on network.
  
## On a peer side
At start of each connection, the peer needs to send its ID to every other peers who are connected. However, at the moment, user's ID are generated randomly with an UUID. But the UUID is too long to be communicated to other peers. To do so, we have to create a method which will encode the original peer ID (which is also the user ID who launched a connection)  into a shortened version which will fit in our techniques.


To send this shortened ID, we have to make the whole network aware that we are connected. To do so, we have to make an advertisement to publish our ID notifying every other peers that we're connected.  
When it's done, we must store all peers that are connected (we know it through their own advertisement). Then for each item, we will select 5 different peers which we will send our marked item. Then a specific resilient advertisement has to be published to signal that this item is available for backup.

## On other Peer side  
A service for crypted item sending for Resilient module has to be created.  
  
Through this service we can send the items that we want to be replicated. In return, we will get back our items through this service then decrypt them.

Crypted items that other peers receives has to be stored somewhere in our Resilient module. Every time those host peers connects, all items backup advertisements have to be published again.