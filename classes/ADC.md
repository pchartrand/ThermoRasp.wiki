# La classe de conversion analogique à digitale.

Elle est responsable de communiquer avec le circuit intégré [TLC1543](https://www.ti.com/lit/ds/symlink/tlc1543.pdf) et de mesurer la tension aux bornes de notre NTC. C'est le code le plus complexe du projet, mais seul le constructeur (à qui on doit indiquer quel canal GPIO utiliser) et la fonction `read` (pour demander la valeur) sont appelées.


```class TLC(object):

    def __init__(self, channel):

    def read(self):
```
