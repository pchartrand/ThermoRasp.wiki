# La classe de conversion analogique à digitale.

Elle est responsable de demander au circuit intégré [ADS1015](https://www.adafruit.com/product/1083) de mesurer la tension aux bornes de notre NTC, ce qui nous permettra de connaître la température actuelle. Seul le constructeur (à qui on doit indiquer quel canal utiliser) et la fonction `read` (pour demander la valeur) sont appelés. 

## Dépendances
Pour l'utiliser, il faut installer blinka 
```
git clone https://github.com/adafruit/Adafruit_Blinka
cd Adafruit_Blinka
sudo python3 setup.py install
```
et circuitpython-ads1x15
`sudo pip3 install adafruit-circuitpython-ads1x15`


```
import board
import busio
import adafruit_ads1x15.ads1015 as _ADS
from adafruit_ads1x15.analog_in import AnalogIn


class ADS(object):
    def __init__(self, channel=_ADS.P0):
        i2c = busio.I2C(board.SCL, board.SDA)
        ads = _ADS.ADS1015(i2c)
        self.chan = AnalogIn(ads, channel)

    def read(self):
        return self.chan.value

    def read_volts(self):
        return self.chan.voltage
```