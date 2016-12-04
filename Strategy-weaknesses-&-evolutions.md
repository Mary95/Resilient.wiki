Our strategy has a big weakness : If all the peers which hosts my backup item are disconnected, we can't retrieve that item.    

We considered several strategies to mitigate the risk of having all 5 peers off network at the same time.
However, it is not compatible with the pre-existant program. We noted down the ones which seemed not "too far" from the existing project.

1. On every connection of a peer to the network, check the last connection time of all peers where the items are replicated. If one of them (or more) didn't connect lately, we choose a new peer.  
        * This strategy requires keeping a list of the peers where items are replicated. It could be complicated to set up. It could also be useful to solve some problems with the suppressing mechanic and to avoid retrieving deprecated version of backup files.     
  
2. Instead of choosing the peers randomly, we could choose them based on certain conditions such as the number of connections in a certain period of time.   
        * Avoids placing items on rarely active accounts   
        * It is necessary to pay close attention to the selection criteria otherwise there is a high risk of selecting each time the same peers.
