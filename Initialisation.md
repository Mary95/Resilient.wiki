First, we need to create an Id_unique who can be read by our later functions. 
For this we will use a function named: "SecureRandom.getInstance()" in "java.security.SecureRandom" library who will return an UUid which have a length accepted by the program. But for make this unique we give the id of the actual peer who is unique for shorten this.

## Our Peer's side
At start of each connection, the peer will send this id thanks to : “ “ in “ “ who is the sender for an advertisement of resilient.

This Id will be send to the network thanks an advertisement which will be call on each connection. With this it will be easiest to connect the peer between them.


## Other Peer reaction