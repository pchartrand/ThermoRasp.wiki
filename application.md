## L'application

L'application flask instancie notre contrôleur et associe des routes à ses méthodes.
```
@app.route('/', methods=['GET'])
@app.route('/status', methods=['GET'])
@app.route('/target', methods=['GET'])
@app.route('/target', methods=['PUT'])
@app.route('/heating', methods=['GET'])
@app.route('/heating', methods=['POST'])
@app.route('/store', methods=['POST'])
@app.route('/temperature', methods=['GET'])
@app.route('/automatic', methods=['GET'])
@app.route('/automatic', methods=['POST'])
@app.route('/manual', methods=['GET'])
@app.route('/manual', methods=['POST'])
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
Notez que `/target` accepte un **PUT**, et que `/heating`, `/store`, `/manual` et `/automatic` acceptent un **POST**.
C'est ainsi que l'on peut changer la température cible, qu'on peut dire au thermostat de démarrer ou d'arrêter le chauffage si nécessaire, qu'on peut changer le mode de fonctionnement entre manuel et automatique, et qu'on peut mémoriser les températures mesurées dans la semaine.
 