# rubistone ORM

**rubistonedb** ORM es un intento de simplificar la persistencia y recupero de datos entre aplicaciones de nodejs y distintas bases de datos.
Está basado en el ORM de django "model".

## Instalación

Para instalar **rubistonedb** simplemente corra el siguiente comando en su consola.

```
$ npm install rubistonedb
```

## Arquitectura

Para usar este ORM se recomienda generar un directorio `models` en donde definir todos los modelos.

> De utilizar una única base de datos, se puede utilizar un archivo llamado `models` en lugar del directorio.

Cada base de datos precisa de su archivo `models` que define:
* Configuración de conexión con la base de datos.
* Manejador entre el ORM y la base de datos.
* Mapa de los objetos que conforman el esquema de datos.

### Ejemplo de un archivo `models`

```
var dbDriver = requirer('');

var db = requirer('');

var models = db(dvDriver);

models.defineModel('todos', {
  'tittle': 'string(50)',
  'description': 'string(200)',
  'creationDate': 'date',
  'status': 'number',
  'modificationDate': 'date'
});

module.exports = models;
```

## Modo de uso

```
var myModels = require('models');

var todos = myModel.getModel('todos');

var task = todos.create();

task.tittle = 'For tomorrow';
task.description = 'Do something';

task.save();
```

## API

* Data Base 
  * [defineModel](defineModel\ \(es\))
  * getModel
  * getSchema
* Model
  * create
  * get
  * getAll
  * getById
* Entity
  * delete
  * fetch
  * save
* Entity Collection
  * delete
  * fetch
  * filter
  * get
  * getAll
  * save
  