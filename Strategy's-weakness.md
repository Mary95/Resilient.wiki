Our strategy has a big weakness : If all peers where one item is replicated are disconnected, we can't back up that item.  

We have reflected on strategies to reduce risk  
Nous avons réfléchis à plusieurs stratégies permettant de réduire le risque d'absence simultanée des 5 peers.  

We considered several strategies to mitigate the risk of having all 5 peers off network at the same time.
Now, not all are compatible with the pre-existant program.
Attention, elles ne sont pas forcément compatibles avec le code existant.  
 1. A chaque connexion, vérifier la date de dernière connexion des peers sur lesquels sont répliqués les items. Et si un (ou plusieurs) peer(s) n'a pas eu de connexion suffisamment récente on en cherche un nouveau. 
 1. On every connection of a peer to the network, check the last connection time of all peers where the items are replicated. 