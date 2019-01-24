## Conversion de voltage en température.

Cette fonction convertit la valeur de tension mesurée en valeur numérique comprise entre 0 et 1023 en une température en degrés celsius.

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
Les coefficients utilisés dépendent du type de NTC et ont été calculés suite à des mesures répétées de température.

Plus de détails [ici](https://github.com/pchartrand/temperature-monitor/blob/master/Samples/ntc_measurements_and_polynomial_regression.png
)