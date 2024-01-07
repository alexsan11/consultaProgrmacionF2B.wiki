Los operadores son las piezas esenciales que permiten que el código asincrónico sea compuesto fácilmente de forma declarativa.

Existen infinidad de operadores, clasificados en grupos:

*  __Operadores de creación__ 

__create()__ Convierte una función onSubscription en un Observable.

__of()__ Simplemente convierte una lista de argumentos en una secuencia observable.

__from()__ Crea una secuencia Observable de una matriz o un objeto que se puede iterar.

* __Operadores de transformación__

__map()__ Transforma cada elemento de la secuencia Observable. Se puede considerar similar a la función de mapa de Array.

* __Operadores de filtrado__ 

 __filter()__ Filtra los elementos de la colección y solo nos obtendremos los que cumplan la condición de filtro.

* __Operadores de combinación__

__merge()__ Merge se suscribe a cada entrada dada y simplemente reenvía (sin hacer ninguna transformación) todos los valores de todos los observables de entrada a la salida. La salida observable sólo se completa una vez que se han completado todas las observables de entrada. Cualquier error entregado por un observable será emitido inmediatamente en la salida del observable.

* __Operadores de multidifusión__

__do()__ Intercepta cada emisión en la fuente y ejecuta una función, pero devuelve una salida que es idéntica a la fuente.

__multicast()__ Devuelve un Observable que emite los resultados de la invocación de un selector en los elementos emitidos por un ConnectableObservable(clase que extiende de Observable) que comparte una sola suscripción al stream subyacente.

* __Operadores de manejo de errores__

Detecta errores en el observable para ser manejado devolviendo un nuevo observable o lanzando un error.

* __Operadores de utilidad__

__toPromise()__ Convierte una secuencia Observable en una promesa compatible con ES2015.

__toArray()__ Convierte una secuencia Observable en un array.

* __Operadores de condicionales__

__find()__ Emite sólo el primer valor emitido por la fuente Observable que cumple con alguna condición.

* __Operadores matematicos__
__count()__ Cuenta el número de emisiones en la fuente y emite ese número cuando se completa la fuente.