# Diagramme bloc

J'ai utilisé Flask comme serveur HTTP.

Flask gère la communication avec le contrôleur via des appels REST, et fait un rendu de l'horaire du thermostat.

Le thermostat et sa logique sont représentés par une classe, qui elle-même fait appel à des classes spécialisées. La communication avec les éléments physiques se fait via l'interface GPIO. L'horaire est sauvegardé dans un fichier YAML. Le pointillé représente une fonctionnalité qui manque à ce jour.

![Components Diagram](Components.png)