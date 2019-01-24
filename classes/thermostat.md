## La classe de thermostat.

Accepte une température cible à la création, ainsi qu'une valeur d'[hystérésis](https://fr.wikipedia.org/wiki/Hyst%C3%A9r%C3%A9sis), soit de sensibilité au changement de température.

![hysteresis](https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/Hysteresiscurve.svg/250px-Hysteresiscurve.svg.png)

En tout temps, on peut changer la valeur cible ou l'hystérésis avec la méthode `set_target`, et vérifier si on devrait chauffer ou non, avec la méthode `check`, qui prend une température comme argument. 

En comparant la température cible à la température actuelle, le thermostat "sait" s'il faut chauffer ou non.

```
class Thermostat(object):
    def __init__(self, target, hysteresis=0.5):
        self.set_target(target, hysteresis)
        self.heating = False

    def check(self, temperature):
        if self.heating:
            target = self.target + self.hysteresis
            self.heating = False if temperature > target else True
        else:
            target = self.target - self.hysteresis
            self.heating = True if temperature < target else False
        return self.heating

    def set_target(self, target, hysteresis=0.5):
        self.target = target
        self.hysteresis = hysteresis
```