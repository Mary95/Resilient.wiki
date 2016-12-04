Our strategy has a big weakness : If all peers, where the items are replicated, are disconnected, we can't back up items.
  
C'est la raison pour laquelle, dans le protocole de résilience que nous avons proposé, chaque item de l'utilisateur est répliqué individuellement sur 5 peers différents choisi aléatoirement. Ainsi tous les items ne sont pas perdus en cas d'absence des 5 peers en même temps.