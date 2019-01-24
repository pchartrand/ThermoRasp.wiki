# La classe de conversion analogique à digitale.

Elle est responsable de communiquer avec le circuit intégré [TLC1543](https://www.ti.com/lit/ds/symlink/tlc1543.pdf) et de mesurer la tension aux bornes de notre NTC. C'est le code le plus complexe du projet, mais seul le constructeur (à qui on doit indiquer quel canal GPIO utiliser) et la fonction `read` (pour demander la valeur) sont appelées.


```class TLC(object):

    def __init__(self, channel):
        GPIO.setup(self.CLOCK, GPIO.OUT)
        GPIO.setup(self.ADDRESS, GPIO.OUT)
        GPIO.setup(self.CS, GPIO.OUT)
        GPIO.setup(self.DATA_OUT, GPIO.IN, GPIO.PUD_UP)
        GPIO.output(self.CS, GPIO.HIGH)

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
