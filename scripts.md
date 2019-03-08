## Scripts

Plusieurs scripts additionnels sont nécessaires pour le contrôle de l'application.

`startup` démarre l'application.

`status.sh` appelle l'application et donne l'état courant.

`manual.sh` permet de fixer la température cible directement.

`set.sh` permet de fixer la température cible.

`store.sh` enregistre la température dans un historique de la semaine.

`automatic.sh` utilise l'horaire pour fixer la température cible automatiquement.

`check.sh` vérifie si le thermostat doit partir le chauffage ou non. C'est lui qui force le démarrage ou l'arrêt du chauffage.

`poll` exécute `check.sh` une fois par minute. Il devrait rouler continuellement une fois l'application démarrée. 

`store` exécute `store.sh` aux trente minutes. Il devrait rouler continuellement une fois l'application démarrée. 

