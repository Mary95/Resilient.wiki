Our strategy has a big weakness : If all peers, where the items are replicated, are disconnected, we can't back up items.  
  This is why, in the resilience protocol that we suggest, every peer's items are replicated one by one on 5 differents peers.





C'est la raison pour laquelle, dans le protocole de résilience que nous avons proposé, chaque item de l'utilisateur est répliqué individuellement sur 5 peers différents choisi aléatoirement. Ainsi tous les items ne sont pas perdus en cas d'absence des 5 peers en même temps.  
Nous avons réfléchis à plusieurs stratégies permettant de réduire le risque d'absence simultanée des 5 peers.  
Attention, elles ne sont pas forcément compatibles avec le code existant.  
 1- A chaque connexion, vérifier la date de dernière connexion des peers sur lesquels sont répliqués les items. Et si un (ou plusieurs) peer(s) n'a pas eu de connexion suffisamment récente on en cherche un nouveau. 