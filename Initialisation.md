## Our Peer's side
At start of each connection, the peer needs to send his ID to every other peers who are connected. However, at the moment, user's ID are generated randomly with an UUID. But the UUID is too long to be communicated to other peers. To do so, we have to create a method which will encode the original peer ID (which is also the user ID who launched a connection)  into a shortened version which will fit in a Message.


To send this shortened ID, we have to make the whole network that we are connected. To do so, we have to make an advertisement to notify every other peers that I'm connected.  
When it's done, we must store all peers who are connected (we know it through their own advertisement). Then for each file, we will select 5 different peers 

## Other Peer reaction  
When another peer sees the Avertisement, he will request my peer ID with an extend version of RequestItemMessage.java. Then, I could reply
At the reception of the advertisement, the others peer will send un message to our peer thanks RequestResilientMessage.java. The title of this message will be the unique id of the peer sender. Each unique id which will be collected thanks this way, will be store in a table. And we will take radomly five unique id in this table and connect our peer with the corresponding peers 