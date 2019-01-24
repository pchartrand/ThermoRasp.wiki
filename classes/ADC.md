# La classe de conversion analogique à digitale.

Elle est responsable de communiquer avec le circuit intégré [TLC1543](https://www.ti.com/lit/ds/symlink/tlc1543.pdf) et de mesurer la tension aux bornes de notre NTC. C'est le code le plus complexe du projet, aussi je ne vous montre que l'essentiel.


```class TLC(object):

    def __init__(self, channel):
      
    def high(self):

    def low(self):

    def cycle(self):

    def convert(self):

    def adress(self, i):

    def read(self):
```
