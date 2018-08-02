# Notas de curso

En Java es más sencillo realizar aplicación web. Es mas simple manejar la parte de red como servidores web y clientes.
 
“La red de redes es una colección de computadoras y otros dispositivos que pueden enviar y recibir datos entre ellos más o menos en tiempo real” (Harold, 2013).

La red se compone de nodos y estos nodos en general son computadoras, (aunque hay otros artefactos que también lo pueden ser). Host es un “nodo” que es una computadora. Cada nodo posee una dirección.

En la actualidad los datos que transitan por las redes se organizan en paquetes y estos saben a dónde ir. El que define esto y como se envían en que formato etc. es el protocolo que define las reglas de juego. El HTTP define como se comunican los servidores y navegadores.

## SISTEMA DE CAPAS

El sistema de red se divide en capas para evitar que el desarrollador de aplicaciones tenga la vida más fácil, cada capa se comunica con la superior y con la inferior solamente.

El sistema de cuatro capas TCP/IP se compone de capa de internet, transporte, aplicación y host.

Casi todo el tiempo la aplicación de Java se comunica con la capa de aplicación, las demás capas están casi siempre ocultas al programador ese es el punto del modelo de capas.

## CAPA HOST NETWORK 
La capa host network es el medio de transmisión como el cable o ondas.En general esta capa no concierne mucho al programador ejemplo si se sabe que el usuario posee Internet de alta velocidad o baja, esto podría influir en la forma en como se aborda el problema.

## CAPA INTERNET
Posee un protocolo que define como se fragmentan los datos en paquetes y como se direccionan los datos a través de la red. IP es el protocolo mas usado en el mundo y es el único que Java entiende.

