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
Notez que `target` accepte un _PUT_, et que `heating` accepte un _POST_.
 