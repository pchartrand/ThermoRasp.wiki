## Composantes

### Raspberrypi
![Raspberrypi](Photos/raspberrypi3b.jpg)
Un serveur linux miniature.

Fournit le serveur http et l'interface [GPIO](https://fr.wikipedia.org/wiki/General_Purpose_Input/Output). Requiert une alimentation USB et une connection ethernet. (un clavier, une souris et un moniteur sont requis pour la configuration initiale, mais pas pour l'opération).

### ARPI600
![ARPI600](Photos/arpi600_l_1_5.jpg)
Interface GPIO compatible avec boucliers Arduino, fournissant horloge, UART, interface XBee et ICSP. Fournit également la conversion analogique à numérique requise pour la mesure de la température. 
La prochaine fois, j'utiliserais un autre circuit plus simple, mais j'avais déjà celui-là. Plus de détails chez [waveshare](https://www.waveshare.com/wiki/ARPI600)

### SSR NC-430B
![Relais à état solide](Photos/ssrnc430b.jpeg)
Permet de contrôler la fournaise. Ce modèle de relais ne requiert que trois volts pour s'activer, ce qui est utile dans notre cas car le GPIO ne fournit que 3.3v.

### Autres composantes
![Composantes a souder](Photos/ntc.jpg)
Le petit machin à gauche est une résistance de protection pour le relais. Il limite le courant de sortie du raspberrypi.

L'autre petit machin bleu à droite est une [résistance à coefficient de température négatif](https://fr.wikipedia.org/wiki/Thermistance#CTN). Sert de thermomètre.
Utilisé avec une résistance dans un circuit de [diviseur de tension](https://fr.wikipedia.org/wiki/Diviseur_de_tension). 


