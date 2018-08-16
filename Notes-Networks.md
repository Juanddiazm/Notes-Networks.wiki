# Notas de curso

## INTRODUCCIÓN
En Java es más sencillo realizar aplicación web. Es mas simple manejar la parte de red como servidores web y clientes.
 
“La red de redes es una colección de computadoras y otros dispositivos que pueden enviar y recibir datos entre ellos más o menos en tiempo real” (Harold, 2013).

"Sistema de comunicación que permite el intercambio de información entre un conjunto de dispositivos autonomos geográficamente dispersos, sobre una base de tiempos total o parcial"(Arboleda, 2012).

La red se compone de nodos y estos nodos en general son computadoras, (aunque hay otros artefactos que también lo pueden ser). Host es un “nodo” que es una computadora. Cada nodo posee una dirección.

En la actualidad los datos que transitan por las redes se organizan en paquetes y estos saben a dónde ir. El que define esto y como se envían en que formato etc. es el protocolo que define las reglas de juego. El HTTP define como se comunican los servidores y navegadores.

## ELEMENTOS DE UNA RED DE COMUNICACIONES

Se compone de elementos físicos y lógicos, físicos como nodos y enlaces y lógicos como el control y administracion de la red y el software básico de comunicaciones.
## SISTEMA DE CAPAS

El sistema de red se divide en capas para evitar que el desarrollador de aplicaciones tenga la vida más fácil, cada capa se comunica con la superior y con la inferior solamente.

El sistema de cuatro capas TCP/IP se compone de capa de internet, transporte, aplicación y host.

Casi todo el tiempo la aplicación de Java se comunica con la capa de aplicación, las demás capas están casi siempre ocultas al programador ese es el punto del modelo de capas.

## CAPA HOST NETWORK 
La capa host network es el medio de transmisión como el cable o ondas.En general esta capa no concierne mucho al programador ejemplo si se sabe que el usuario posee Internet de alta velocidad o baja, esto podría influir en la forma en como se aborda el problema.

## CAPA INTERNET
Posee un protocolo que define como se fragmentan los datos en paquetes y como se direccionan los datos a través de la red. 

IP es el protocolo más usado en el mundo y es el único que Java entiende. IP actualmente se descompone en dos protocolos 
IPv4 y IPv6 el primero usa direcciones de 32 bits y el segundo de 128 bits. Esto implica que IPv6 permite mucho más espacio en internet.

* Total de espacio IPv4: 4,294,967,296 direcciones.
* Total de espacio IPv6: 340,282,366,920,938,463,463,374,607,431,768,211,456 direcciones.

Es esta capa la que permite la comunicación entre host es decir permite la comunicación entre redes heterogéneas.

## CAPA DE TRANSPORTE

Esta capa se encarga de que los paquetes de datos lleguen en el orden en que se enviaron y que los paquetes no se dañen o se pierdan. Sí hay perdida de información la capa puede solicitar reenvió de información.

En este nivel existen dos protocolos el TCP permite la retransmisión de datos perdidos o dañados y la entrega de paquetes en el orden en que fueron enviados y el UDP detecta paquetes dañados, pero no garantiza que los paquetes se lleguen en el orden correcto.

UDP es mas rápido que TCP pero se considera un protocolo no confiable pero esto no suena tan mal como parece.

## CAPA DE APLICACIÓN.

Gestiona los datos después de pasar por la capa de transferencia. El protocolo es HTTP (el más común). Es aquí donde funcionan los programas de computadora hay otros como FTP para transferencia de archivos o IMAP usada en correo electrónico o BitTorrent para compartir archivos o Skype para comunicación.

## IP, TCP y UDP

IP se desarrolló en medio de la guerra fría, dadas las necesidades que tenían los militares de compartir información, requerían un sistema robusto y que permitiera la comunicación entre diferentes equipos de cómputo y que fuera dinámica. IP es capaz de llegar a un punto a través de diversas rutas. TCP se sobrepone en IP para hacer que los paquetes lleguen en el orden que se requiere (dado que IP no cumple con ello).

La identificación de red define a los sistemas que están ubicados en el mismo segmento físico. Maneja un numero entre 0 y 255.

TCP requiere mayor uso de recursos por ello si no es tan relevante el hecho de que se pierdan algunos paquetes o que lleguen en el orden correcto se puede hacer uso de UDP dado que es más rápido. Un ejemplo de esto podría ser reproducción de audio o video (la pérdida o desincronización no afectan mucho la calidad en estos casos).

## DIRECCIONES DE IP Y NOMBRES DE DOMINIO.
Hay un poco más de cuatro mil millones de direcciones IP posibles hoy en día ya hacen falta direcciones IP es porque que hay un rápido tránsito a IPv6.

Las direcciones IP se “traducen” a URL que los humanos recordamos mejor.

Cuando se programa lo ideal es generar direcciones IP diferentes cada vez que se inician las aplicaciones.

El protocolo de configuración dinámica de host (DHCP, Dynamic Host Configuration Protocol) es un estándar TCP/IP diseñado para simplificar la administración de la configuración IP de los equipos de nuestra red.

## PUERTOS
Dado que las computadoras actuales hacen muchas cosas al tiempo se requiere el concepto de puerto de red, se usan para organizar las diferentes solicitudes o tráfico en red. Cada computadora con una dirección IP tiene 65.535 puertos. Por ejemplo, HTTP, el protocolo subyacente de la Web, comúnmente usa el puerto 80.

Algunos puertos son dedicados para ciertos protocolos de la capa de aplicación.

## INTERNET
Internet es una red basada en IP que conecta a muchos países del mundo, cada computadora tiene al menos una dirección IP y esta es una de las reglas que debe respetar esta red, no pueden haber host con la misma dirección IP. 

## BIBLIOGRAFÍA
Harold, E. R. (2013). Java Network Programming. O’Reilly Media.
http://ipv6.mx/index.php/component/content/article/189-ipv4-vs-ipv6-icual-es-la-diferencia
http://www.ite.educacion.es/formacion/materiales/85/cd/linux/m2/servidor_dhcp.html

