

EventMachine
================

[![Build Status](http://img.shields.io/travis/Addvilz/eventmachine.svg?style=flat-square)](https://travis-ci.org/Addvilz/eventmachine)
[![NPM](http://img.shields.io/npm/v/eventmachine.svg?style=flat-square)](https://www.npmjs.com/package/eventmachine)
[![Bower](http://img.shields.io/bower/v/eventmachine.svg?style=flat-square)](http://bower.io/search/?q=eventmachine)
[![Apache-2.0](http://img.shields.io/npm/l/eventmachine.svg?style=flat-square)](https://github.com/Addvilz/eventmachine/)

EventMachine es un emisor de eventos ligero con ejecución diferida.

### ¿Por qué otro más?!

Necesitaba un emisor de eventos que:

1. funcione en un navegador;
2. no consuma muchos recursos (EventMachine pesa solo 1.4kB minificado);
3. no tenga dependencias externas;
4. los callbacks se ejecuten en una pila de ejecución limpia;
5. con una curva de aprendizaje análoga a la de un plátano;

### ¿Cuál es la diferencia entre EventMachine y X?

EventMachine es bastante similar a muchos otros emisores de eventos que existen, siendo la única diferencia mayor que todas las llamadas a controladores de eventos están envueltas dentro de una llamada a la función JavaScript `setTimeout` con un valor de tiempo de espera `0`.

Esto obliga a que los controladores de eventos se coloquen y ejecuten al final de la pila de ejecución al 'pausar' la ejecución de JavaScript, proporcionando tiempo para que los hilos de renderizado del navegador se pongan al día.

Encontré que esto era un problema importante al usar otras implementaciones de emisores de eventos, por ejemplo, la de backbone.

Puedes ver una demostración de cómo esto afecta el renderizado de la UI en [este JSFiddle](https://jsfiddle.net/atnwp3nc/4/).

Puedes leer más sobre el efecto que esto tiene en [esta pregunta de StackOverflow](http://stackoverflow.com/questions/779379/why-is-settimeoutfn-0-sometimes-useful), especialmente [esta respuesta](http://stackoverflow.com/a/4575011/1653859).

### Dependencias

Ninguna.

### Instalación

- clona este repositorio; o
- descarga el `dist/eventmachine.js`; o
- `bower install eventmachine`; o
- `npm install eventmachine`.

### Uso de ejemplo

```js
var options = {};
var eventMachine = EventMachine(options);

eventMachine.on('some:demo:event', function (arg1, arg2) {
    console.log(arg1, arg2);
});

eventMachine.emit('some:demo:event', 'arg1 value', 'arg2 value');
```

### API de Instancia

Estos métodos están disponibles para una EventMachine instanciada, por ejemplo, después de que se llame al constructor `EventMachine(opts)`.

#### on(event,callback)

Agrega un oyente al final del arreglo de oyentes para el evento especificado.

#### emit(event, ...args)

Emite un evento con el nombre dado y argumentos opcionales.

#### forward(event)

Obtiene un wrapper para reenviar la llamada dada al controlador de eventos. Esta función es bastante útil, ya que te permite hacer esto:

```js
document.getElementById('button')
    .addEventListener('click', eventMachine.forward('some:event'));
```

o esto

```js
$('#button').click(eventMachine.forward('some:event'));
```

#### removeListener(event, listener)

Elimina un oyente del arreglo de oyentes para el evento especificado.

#### removeAllListeners(event)

Elimina todos los oyentes del arreglo de oyentes para el evento especificado.

#### listeners(event)

Devuelve un arreglo de oyentes para el evento especificado.

#### setDeferredFor(event, state)

Activa o desactiva la ejecución diferida para el controlador, para todos los controladores actuales y futuros del evento dado.

### API Estática

Estos métodos están disponibles directamente mediante `EventMachine.{method}`.

#### EventMachine.extend(object, options)

Extiende un objeto con la funcionalidad de EventMachine. Funciona de manera similar a la fábrica `EventMachine()`, pero en lugar de dar una nueva instancia de EventMachine, este método devuelve la instancia dada del objeto ya existente con toda la funcionalidad de EventMachine.


```js
var foo = new function () {};

EventMachine.extend(foo);

foo.on('bar', function (arg) {
    console.log(arg);
});

foo.emit('bar', 'value'); // value

```

### Desactivar la ejecución diferida para un solo controlador

Considera este ejemplo:

```js
var handler = new function () {};
handler.disableDeferred = true;

em.on('event', handler); // Executes immediately
```

### Opciones

`debug: true/false`: imprime mensajes de depuración en su mayoría inútiles

`disableDeferred`: desactiva la ejecución diferida para toda la instancia de EventMachine.

`disableDeferredFor`: objeto con el nombre del evento como clave y un booleano como valor: desactiva la ejecución diferida para los eventos indicados por nombre.

`eventErrorHandler: function (e, eventName, args, eventHandler)`: hace algo cuando el evento invocado comete un error

### Consideraciones de rendimiento

Como puedes imaginar, envolver la ejecución en setTimeout consume recursos y ... ¿tiempo? Sin intención de hacer un juego de palabras.

Considera el siguiente benchmark (máquina de oficina promedio) ejecutando ee.emit(x)) con una función de callback vacía X número de veces:

|          |  10k  |  100k |   1m  | 10m |
|:--------:|:-----:|:-----:|:-----:|:---:|
|  Direct  | 1-3ms |  15ms | 120ms |  1s |
| Deferred |  60ms | 600ms |  6.8s |  ?? |

La única diferencia entre ambos es que la ejecución del callback está envuelta en setTimout, nada más. Por lo tanto, debes tener cuidado con cuántos emits realizas. Por esa razón, es posible desactivar esto ya sea globalmente para la instancia del emisor, para un evento por nombre y para cada controlador por separado.

### Advertencias

Desde la v1.1.1 en Firefox, la ejecución del controlador de eventos se retrasa por 4ms. Esto es para compatibilizar con el valor mínimo de timeout de 4ms de Firefox.
Esto no debería ser un impedimento en la mayoría de los casos; sin embargo, actualmente estoy buscando activamente cómo sortear esta limitación.

### Ejecutar pruebas

Ejecutar las pruebas requiere que instales las dependencias de desarrollo mocha y chai (ver package.json). Luego podrás ejecutar las pruebas usando el comando `npm test`.

### Licencia

Bajo los términos y condiciones de la licencia Apache 2.0.
