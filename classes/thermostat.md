## La classe de thermostat.

Accepte une température cible à la création, ainsi qu'une valeur d'[hystérésis](https://fr.wikipedia.org/wiki/Hyst%C3%A9r%C3%A9sis), soit de sensibilité au changement de température.

En tout temps, on peut changer la valeur cible ou l'hystérésis avec la méthode `set_target`, et vérifier si on devrait chauffer ou non, avec la méthode `check`, qui prend une température comme argument.

![hysteresis](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/Hysteresiscurve.svg/250px-Hysteresiscurve.svg.png)