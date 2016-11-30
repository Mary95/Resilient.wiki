First, we need to create an Id_unique who can be read by our later functions. 
For this we will use a function named: "SecureRandom.getInstance()" in "java.security.SecureRandom" library who will return an UUid which have a length accepted by the program. But for make this unique we give the id of the actual peer who is unique for shorten this.

## Our Peer's side
At start of each connection, the peer will send this id thanks to : “ “ in “ “ who is the sender for an advertisement of resilient.

This Id will be send to the network thanks an advertisement which will be call on each connection. With this it will be easiest to connect the peer between them.


## Other Peer reaction
At the reception of the advertisement, the others peer will send un message to our peer thanks RequestResilientMessage.java. The title of this message will be the unique id of the peer sender. Each unique id which will be collected thanks this way, will be store in a table. And we will take radomly five unique id in this table and connect our peer with the corresponding peers 