Los operadores son las piezas esenciales que permiten que el código asincrónico sea compuesto fácilmente de forma declarativa.

Existen infinidad de operadores, clasificados en grupos:

*  __Operadores de creación__ 

__create()__ Convierte una función onSubscription en un Observable.

![image](https://github.com/alexsan11/consultaProgrmacionF2B/assets/115738993/ceaeac6c-00bd-4889-b025-50d271eaaf32)


__of()__ Simplemente convierte una lista de argumentos en una secuencia observable.

![image](https://github.com/alexsan11/consultaProgrmacionF2B/assets/115738993/130d0318-fb28-4aa0-84f1-82118b209efa)


__from()__ Crea una secuencia Observable de una matriz o un objeto que se puede iterar.

![image](https://github.com/alexsan11/consultaProgrmacionF2B/assets/115738993/08739c31-8534-4e3f-bacd-73be99ba1d2b)


* __Operadores de transformación__

__map()__ Transforma cada elemento de la secuencia Observable. Se puede considerar similar a la función de mapa de Array.

![image](https://github.com/alexsan11/consultaProgrmacionF2B/assets/115738993/341bf9fd-9967-45a7-8735-63ab11c0f233)


* __Operadores de filtrado__ 

 __filter()__ Filtra los elementos de la colección y solo nos obtendremos los que cumplan la condición de filtro.

![image](https://github.com/alexsan11/consultaProgrmacionF2B/assets/115738993/c12b954f-0376-4ccc-8053-985a4854be07)

* __Operadores de combinación__

__merge()__ Merge se suscribe a cada entrada dada y simplemente reenvía (sin hacer ninguna transformación) todos los valores de todos los observables de entrada a la salida. La salida observable sólo se completa una vez que se han completado todas las observables de entrada. Cualquier error entregado por un observable será emitido inmediatamente en la salida del observable.

![image](https://github.com/alexsan11/consultaProgrmacionF2B/assets/115738993/71f0f7d5-3eff-443a-b260-9d13100ac1a9)


* __Operadores de multidifusión__

__do()__ Intercepta cada emisión en la fuente y ejecuta una función, pero devuelve una salida que es idéntica a la fuente.

![image](https://github.com/alexsan11/consultaProgrmacionF2B/assets/115738993/2ef588fb-691c-42b3-a9d0-968d4db95608)


__multicast()__ Devuelve un Observable que emite los resultados de la invocación de un selector en los elementos emitidos por un ConnectableObservable(clase que extiende de Observable) que comparte una sola suscripción al stream subyacente.

![image](https://github.com/alexsan11/consultaProgrmacionF2B/assets/115738993/1f6fbefc-1e65-4414-93a4-63876d8dfdd6)


* __Operadores de manejo de errores__

__ cacht()__ Detecta errores en el observable para ser manejado devolviendo un nuevo observable o lanzando un error.

![image](https://github.com/alexsan11/consultaProgrmacionF2B/assets/115738993/15c8ec76-2e84-41fe-b8d2-846200caf6ec)


* __Operadores de utilidad__

__toPromise()__ Convierte una secuencia Observable en una promesa compatible con ES2015.

![image](https://github.com/alexsan11/consultaProgrmacionF2B/assets/115738993/b5d20af6-685e-461e-a830-e12a0ffbc086)


__toArray()__ Convierte una secuencia Observable en un array.

* __Operadores de condicionales__

__find()__ Emite sólo el primer valor emitido por la fuente Observable que cumple con alguna condición.

![image](https://github.com/alexsan11/consultaProgrmacionF2B/assets/115738993/2889f31d-3d45-4125-8cd1-e720d03d94d0)


* __Operadores matematicos__
__count()__ Cuenta el número de emisiones en la fuente y emite ese número cuando se completa la fuente.

![image](https://github.com/alexsan11/consultaProgrmacionF2B/assets/115738993/c07fe38e-f062-4c33-9810-8210e3571512)
