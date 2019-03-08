# Diagramme bloc

J'ai utilisé Flask comme serveur HTTP.

Flask gère la communication avec le contrôleur via des appels REST, et fait un rendu de l'horaire du thermostat.

Le thermostat et sa logique sont représentés par une classe, qui elle-même fait appel à des classes spécialisées. La communication avec les éléments physiques se fait via l'interface GPIO ou I2C. L'horaire est sauvegardé dans un fichier YAML. L'historique n'est pas géré par le contrôleur, mais délégué à une classe dédiée et sauvegardé en mémoire seulement.

![Components Diagram](Components.png)