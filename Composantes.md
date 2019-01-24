![Raspberrypi](Photos/raspberrypi3b.jpg)
Serveur linux miniature.
Fournit le serveur http et l'interface GPIO.

![ARPI600](Photos/arpi600_l_1_5.jpg)
Interface GPIO. Fournit connectivité supplémentaire et conversion analogique à numérique requise pour la mesure de la température.

![Relais à état solide](Photos/ssrnc430b.jpeg)
Permet de contrôler la fournaise. Ce modèle de relais ne requiert que trois volts pour s'activer, ce qui est utile dans notre cas car le GPIO ne fournit que 3.3v.

![Composantes a souder](Photos/ntc.jpg)
Résistance à coefficient de température négatif. Sert de thermomètre.
Utilisé avec une résistance dans un circuit de diviseur de potentiel. 

Résistance de protection pour le relais. Limite le courant de sortie du raspberrypi.
