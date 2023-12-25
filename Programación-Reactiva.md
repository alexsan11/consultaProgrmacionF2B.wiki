__Realizar una consulta sobre la programación Reactiva__

__Programación Reactiva__

La programación reactiva es un paradigma enfocado en el trabajo con flujos de datos finitos o infinitos de manera asíncrona, permitiendo que estos datos se propaguen generando cambios en la aplicación, es decir, “reaccionan” a los datos ejecutando una serie de eventos.

* __Manifiesto Reactivo__

El Manifiesto Reactivo sustenta los principios de la programación reactiva, es decir, se puede considerar como guía o mapa del tesoro de la programación reactiva

__Los 4 principios del Manifiesto Reactivo__

__Responsivo:__ la capacidad de respuesta significa que los problemas pueden detectarse rápidamente y tratarse con eficacia. Se enfocan en proporcionar tiempos de respuesta rápidos y consistentes Y simplifica el manejo de errores, genera confianza en el usuario final y fomenta una mayor interacción.

__Resiliente:__ El sistema se mantiene receptivo frente a fallas. La resiliencia se logra mediante la replicación, la contención, el aislamiento y la delegación. La recuperación de cada componente se delega a otro componente (externo) y la alta disponibilidad se garantiza mediante la replicación cuando sea necesario. El cliente de un componente no tiene la carga de manejar sus fallas.

__Elástico:__ El sistema se mantiene receptivo bajo una carga de trabajo variable. De esta manera, pueden reaccionar ante los cambios de frecuencia mediante peticiones, para aumentar o reducir los recursos. Admiten algoritmos de escalado predictivos y reactivos al proporcionar medidas relevantes de rendimiento en vivo.

__Orientado a mensajes:__ Se minimiza la unión entre componentes cuando se establecen interacciones basada en el intercambio de mensaje de manera asíncrona, es decir, que no coinciden en el tiempo.

* __Patrón observer__

* __Ventajas / Desventajas__

     * Ventajas

     1 Uso eficiente de recursos

     2 Mantenibilidad

     3 Esca-labilidad

     4 Facilidad en el manejo del backpressure

     5 Implementación


