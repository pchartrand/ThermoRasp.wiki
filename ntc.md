## Conversion de voltage en température.

```
def convert_to_temperature(value):
    REFERENCE_VOLTS = 5.04
    A = 3.296
    B = -22.378
    C = 70.951
    D = -49.382
    volts = (value / 1023.0) * REFERENCE_VOLTS;
    return A*volts**3 + B*volts**2 + C*volts + D
```