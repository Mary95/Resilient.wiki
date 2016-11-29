We will explain the way that we had imagined for the save and backup of the peer's files.

## File's Save
In first we will save all the files with the itemsender in a registory create for this peer to each peer connected with our at this moment. 
A function should be create at the deconnection of the peer. This function will send all the files of our peer to his connected peer after encrypt them thanks jxtaItemsSenderService.

## File's Back up
When a peer will start his connection, he will send his id for showing his connection. A good way to recover his file, should be to ask at his connected peer to send them like answer. After a decryption of them, a function will compare the last time we used it with the peer's file and save them on our peer if this back'up files was edited more recently than the peer's file else we will send the peer's file to the peer connected