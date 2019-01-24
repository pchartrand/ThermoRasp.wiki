## Scripts

Cinq scripts additionnels sont nécessaires pour le contrôle de l'application.

`startup.sh` démarre l'application.

`status.sh` appelle l'application et donne l'état courant.

`set.sh` permet de fixer la température cible.

`check.sh` vérifie si le thermostat doit partir le chauffage ou non. C'est lui qui force le démarrage ou l'arrêt du chauffage.

`poll.sh` exécute `check.sh` une fois par minute. Il devrait être lancé une fois l'application démarrée et rouler continuellement.


