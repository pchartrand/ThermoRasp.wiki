## L'application

L'application flask instancie notre contrôleur et associe des routes à ses méthodes.
```
@app.route('/', methods=['GET'])
@app.route('/status', methods=['GET'])
@app.route('/target', methods=['GET'])
@app.route('/target', methods=['PUT'])
@app.route('/heating', methods=['GET'])
@app.route('/heating', methods=['POST'])
@app.route('/temperature', methods=['GET'])
@app.route('/schedule', methods=['GET'])
```

L'url par défaut est une page [html](index-page.png) qui présente la situation présente ainsi que l'horaire de la semaine. 
Les autres URL sont pour l'interface REST et retournent du JSON, par exemple pour `/status`

```
{
"target": "15.0",
"temperature": "18.0",
"heating": false
}
```
Notez que `/target` accepte un **PUT**, et que `/heating` accepte un **POST**.
C'est ainsi que l'on peut changer la température cible, et qu'on peut dire au thermostat de démarrer ou d'arrêter le chauffage si nécessaire.
 