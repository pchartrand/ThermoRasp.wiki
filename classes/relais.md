# La classe de relais

Sa responsabilité est d'ouvrir ou de fermer le relais. Elle utilise la librairie `gpiozero`.


```
from gpiozero import LED

class Relay(object):
    def __init__(self, pin):
        self.relay = LED(pin)

    def on(self):
        self.relay.on()

    def off(self):
        self.relay.off()
```