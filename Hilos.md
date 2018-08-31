Un programa no es mas que un conjunto de instrucciones maquina, mientras que el proceso surge cuando un programa se pone en ejecución.

Estados de un proceso

Nuevo: El proceso existe pero no tiene recursos.
Listo: Tiene todo pero esta esperando que se le asigne un turno.
En espera: Se espera dado que hay una necesidad ya sea un recurso, información.
Terminado: Finalizo su ejecución y se dispone a devolver los recursos.

## Gestión de memoria
ROM: Contiene las instrucciones básicas. No modificable.
RAM: Se guarda la información del software en ejecución. Modificable y temporal.
Memoria secundaria: Discos internos o extraibles.
El procesador no puede usar directamente los datos de estos, debe pasarlo primero a la memoria RAM.

El admin de memoria cumple con:
a) Solicitar memoria
b) Liberar memoria
c) Compartir memoria

Los procesos se sincronizan mediante el uso de semáforos y monitores, especialmente cuando cuando un mismo recurso es solicitado por diversos procesos.

## MULTIHILOS

### Diferencia entre multihilo y multiproceso
Un proceso tiene un conjunto complejo de variables, mientras que los hilos las comparten.

Están hechos para el procesamiento en paralelo.
Usados en algorimos de busqueda ordenamiento, algunas operaciones entre matrices y muchos algoritmos recursivos.

## Propiedades de los hilos
a) Hilos nuevos : Se crea con el operador new.
b) Hilos ejecutables: Al invocar el metodo start(), esto no indica que este en ejecucion, se ejecuta cuando el sistema operativo le da el tiempo de procesador necesario para ejecutarse. 
c)Hilos bloqueados: Se bloquea cuando se invoda el metodo sleep(), cuando esta ejecutando una operacion que genera un bloqueo es decir que espera que se realize un proceso para poder seguir ejecutandose.
El hilo trata de agarrar un objeto que ya ha sido agarrado por otro hilo.

d) Hilo muerto

Cuando termina de ejecutarse.
Por una excepción no capturada termino la ejecución del método. Es decir abruptamente.










