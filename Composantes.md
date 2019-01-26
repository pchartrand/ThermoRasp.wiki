## Composantes

### Raspberrypi
![Raspberrypi](Photos/raspberrypi3b.jpg)
Un serveur linux miniature.

Fournit le serveur http, l'interface [GPIO](https://fr.wikipedia.org/wiki/General_Purpose_Input/Output), et [I2C](https://en.wikipedia.org/wiki/I%C2%B2C). Requiert une alimentation USB et une connection ethernet. (un clavier, une souris et un moniteur sont requis pour la configuration initiale, mais pas pour l'opération).

### ADS1015
![ADS1015](Photos/ads1015.jpeg)
Convertisseur analogique à numérique 12 bits avec Interface I2c. Fournit la conversion analogique à numérique requise pour la mesure de la température. 

### SSR NC-430B
![Relais à état solide](Photos/ssrnc430b.jpeg)
Permet de contrôler la fournaise. Ce modèle de relais ne requiert que trois volts pour s'activer, ce qui est utile dans notre cas car le GPIO ne fournit que 3.3v.

### Autres composantes
![Composantes a souder](Photos/composantes.jpg)
Le petit machin à gauche est une résistance de protection pour le relais. Il limite le courant de sortie du raspberrypi.

L'autre petit machin bleu plus à droite est une [résistance à coefficient de température négatif](https://fr.wikipedia.org/wiki/Thermistance#CTN). Sert de thermomètre.
Utilisé avec une résistance dans un circuit de [diviseur de tension](https://fr.wikipedia.org/wiki/Diviseur_de_tension). 


