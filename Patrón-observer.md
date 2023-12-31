En este patrón, tenemos un objeto Observable al que podemos suscribirnos, y cada vez que haya un cambio en su valor seremos informados. A esto se le conoce como Publicador-Suscriptor.

__Finalidad__

El patrón Observer trabaja con dos tipos de actores: por un lado, el sujeto, es decir, el objeto cuyo estado quiere vigilarse a largo plazo. Por otro lado, están los objetos observadores, que han de ser informados de cualquier cambio en el sujeto. Sin el patrón Observer, los objetos observadores tendrían que solicitar al sujeto regularmente que les enviase actualizaciones acerca de su estado (status updates). Cada una de estas solicitudes conllevaría tiempo de computación y requeriría, además, ciertos recursos de hardware.

__Estructura del patrón de diseño Observer__

![imagen](https://github.com/alexsan11/consultaProgrmacionF2B/assets/115738993/5025e184-1fb5-4dd6-a646-4a4e85ad20fc)

Los componentes del patrón se explican a continuación:

__IObservable:__ Interface que deben de implementar todos los objetos que quieren ser observados, en ella se definen los métodos mínimos que se deben implementar.

__ConcreteObservable:__ Clase que desea ser observada, ésta implementa IObservable y debe implementar sus métodos.
    
__IObserver:__ Interfaces que deben implementar todos los objetos que desean observar los cambios de IObservable.
    
__ConcreteObserver:__ Clase concreta que está atenta de los cambios de IObserver, esta clase hereda de IObserver y debe de implementar sus métodos.
