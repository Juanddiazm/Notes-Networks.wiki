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

# PRIORIDADES DE LOS HILOS
De forma predeterminada un hilo hereda la prioridad de su padre.
Las prioridades se pueden definir con setPriority(), donde ** MIN_PRIORITY** es 1, **NORM_PRIORITY** es 2 y **MAX_PRIORITY** es 5.
Ahora bien, se hay varios hilos con la misma prioridad el programador de hilos seleccionara alguno de forma arbitraria.
El método **Join()**, espera que todos los hilos terminen su ejecución antes de hacer una actividad siguiente.

## GRUPOS DE HILOS: LA CLASE THREADGROUP
Cuando se tienen muchos hilos y se quieran agrupar por función, se puede realizar gracias a la clase **ThreadGroup**.

## SINCRONIZACION
La idea es evitar el acceso simultaneo a un objeto compartido.
En Java si se quiere sincronizar se debe usa el método **synchronized**
Ejm: 
	Public synchronized void setValorCuenta(int numCuenta, int valor){
	.
	.
	}
Cuando un hilo llama a un método sincronizado, se garantiza que otro hilo no pueda ejecutar cualquier método sincronizado, sobre ese mismo objeto. 










