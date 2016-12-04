Our strategy has a big weakness : If all peers where one item is replicated are disconnected, we can't back up that item.  
  This is why, in the resilience protocol that we suggest, every peer's items are replicated one by one on 5 differents peers randomly chosen.
  
We have reflect about strategy to reduct danger  
Nous avons réfléchis à plusieurs stratégies permettant de réduire le risque d'absence simultanée des 5 peers.  
Attention, elles ne sont pas forcément compatibles avec le code existant.  
 1. A chaque connexion, vérifier la date de dernière connexion des peers sur lesquels sont répliqués les items. Et si un (ou plusieurs) peer(s) n'a pas eu de connexion suffisamment récente on en cherche un nouveau. 