Si se quiere conectar varias redes LAN se puede usar un puente o switch.
## Usos de los puentes
Enlace punto a punto: entre un receptor y un emisor.(unicasting)

**Redes de difusión:** broadcasting, cuando se quiere que el mensaje se envié a todos es decir un emisor y múltiples receptores.

**Enlace de datos:** Interfaz entre los bits que aporta la capa de transporte, constituye estos datos en algo mas conciso, arma las tramas. Se garantiza que el orden en que se envían los datos sea el orden de llegada. Ademas regula el flujo de datos, es decir que el emisor emita a una frecuencia determinada, y el recepto recibe a una frecuencia diferente, la capa de red trata de sincronizar esta frecuencia. Esto se reduce a 1) Entramado, 2) Control de errores, 3)Control de flujos.

Existen 4 tipos de algoritmos para el entramado de red.
1) Conteo de bytes: Se tienen banderas que me definen cuantos bits siguen a la derecha de este bit.


Dos redes LAN separadas tienen el doble de la capacidad de una sola LAN. Para que se mantenga se debe evitar enviar trafico a los puertos en los que no se necesita. Este comportamiento evita que la LAN se obstruya dado que los switch deciden cuando enviar o no información.

Para que estos beneficios pudieran estar fácilmente disponibles, los puentes ideales tendrían que ser totalmente transparentes. No se requiere cambiar componentes de hardware o software ni configurar direcciones de ningun tipo ni cambiar tablas o parametros.

Para tener una switch transparente se requieren dos algoritmos:
1)Algoritmo de aprendizaje para detener trafico innecesario.
2) Algoritmos de arbol de expasion para romper ciclos entre switches.

## Puentes de aprendizaje

Una forma simple de implementar este esquema es mediante una gran tabla (hash) dentro del puente. La tabla
puede listar cada posible destino y a qué puerto de salida pertenece.
Cuando se conectan por primera vez los puentes, todas las tablas de hash están vacías.

Ninguno de los puentes sabe dónde se encuentran los destinos, por lo que utilizan un algoritmo de inundación: todas
las tramas que llegan con un destino desconocido se envían por todos los puertos a los que está conectado el puente, excepto por el que llegaron. Con el paso del tiempo, los puentes aprenden dónde están los destinos.

## Puentes con árbol de expansión
El algoritmo de árbol de expansión permite tratar una red en forma de grafo como si fuera un árbol.
Para ello, lo que se hace es establecer un nodo como raíz, e ignorar alguno de los arcos del grafo, de manera que el resultado tenga forma de árbol. Además de impedir bucles, el algoritmo de árbol de expansión también permite obtener las rutas mínimas entre nodos de la red.

El algoritmo es el siguiente:

**1.** Escoger un puente como raíz del árbol ficticio

**2.** Para cada puerto de cada puente, calcular el coste de llegar desde él hasta el puente raíz

**3.** Para cada subred, establecer como puerto designado el más cercano al puente raíz (el que tiene
el puerto de menor coste)

Una vez completado el proceso, el reenvío de tráfico deberá hacerse únicamente a través de los puertos
designados. De esta manera, se asegura que no habrá bucles. 

## Repetidores, hubs, puentes, switches, enrutadores y puertas de enlace (gateways)

https://www.monografias.com/docs110/internetworking/image022.png

