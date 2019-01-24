# La classe de conversion analogique à digitale.

Elle est responsable de demander au circuit intégré [TLC1543](https://www.ti.com/lit/ds/symlink/tlc1543.pdf) présent surle le ARPI600 et de mesurer la tension aux bornes de notre NTC, ce qui nous permettra de connaître la température actuelle. C'est le code le plus complexe du projet, mais seul le constructeur (à qui on doit indiquer quel canal GPIO utiliser) et la fonction `read` (pour demander la valeur) sont appelés. 


```class TLC(object):

    def __init__(self, channel):
        GPIO.setup(self.CLOCK, GPIO.OUT)
        GPIO.setup(self.ADDRESS, GPIO.OUT)
        GPIO.setup(self.CS, GPIO.OUT)
        GPIO.setup(self.DATA_OUT, GPIO.IN, GPIO.PUD_UP)
        GPIO.output(self.CS, GPIO.HIGH)
        self.channel = channel
        self.data = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]

    def read(self):
        GPIO.output(self.CS, GPIO.LOW)
        self.cycle()
        self.cycle()
        for i in range(14):
            self.high()
            if i < 4:
                self.adress(i)
            if i < 10:
                self.data[i] = GPIO.input(self.DATA_OUT)
            if i == 10:
                GPIO.output(self.CS, GPIO.HIGH)
            sleep(self.SLEEPTIME)
            self.low()
            sleep(self.SLEEPTIME)
        return self.convert()
```
### Note
Attention, il faut souder un fil entre la patte 15 (CS) du TLC1543 et la sortie 19 GPIO pour avoir des valeurs fiables.
![modif](Photos/TLC1453_modif.jpg)