# DIRECCIONES IP
## Direcciones classfull
Dividida en 2 partes: 1 para identificar la red y la otra para identificar el equipo.

### Mascara de red: 
Usada para identificar que equipos se encuentran dentro de una misma red.
Hay 5 clases de direcciones IP A, B, C y D, E (estas dos últimas son especiales).

## Clase A (/8): 
Redes Grandes, permite un máximo de 16'777.214(2^24 -2) permite definir 126 redes (2^7 -2).
Este tipo de redes empiezan con 0. Los 7 primeros bits identifican la red y los 24 restantes el host.

## Clase B (/16):
Redes medianas, permite 65534(2^16 -2) equipos, capacidad de 2 ^30 el 25% del total de IPv4 permite definir 16384 (2^14).

Primeros bits 1 0, los primeros 14 identifican la red y los 16 el host.


## Clase C (/24):
Usadas para redes pequeñas (LAN).

254(2^8 -2) equipos, capacidad de 2^29 aproximadamente el 12.52 % de IPv4, permite definir 2'097152 de redes (2^21).

Primero bits (110) los 21 primeros definen la red y los 8 restantes el host.

HOY DIA EL MAS USADO.

## Clase D
Cuatro primeros bits 1110 usada para comunicaciones multicast (mensajes desde un host hacia un grupo de host dentro de la red).

## Direcciones clase E
Fines experimentales, sus primeros bits 1111.

# Limitaciones de direccionamiento
Medidas para el problema de agotamiento de direcciones:
1) Sub-espacio de direcciones IP.
2) Classless interdomain routing(CIDR).
3) Direccionamiento privado y traductor de direcciones de red (NAT).

# Dirección de loopback
Se usa para probar el correcto funcionamiento del protocolo IP en el equipo local (localhost).


# DNS: Domain Name System
"Base de datos distribuida que proporciona un sistema jerárquico de nombres para identificar a los equipos de Internet"

se compone de: 1) Cliente DNS o resolver o resolutores. 2) Servidor de nombres (name serves). 3) Espacio de nombres de dominio.

## Espacio de dominio
Estructura arbolar donde el nodo padre o dominio tiene sub-dominios o hijos por ejemplo el dominio edu y el subdominio icesi (icesi.edu).

## INETADDRESS
La clase InetAddress en Java permite trabajar con direcciones IP y con DNS de forma sencilla. Permite hacer referencia a un equipo en una red. Pero no un intercambio de información.

## FACTORY METHODS 
### Métodos estáticos
InetAddress.getLocalHost(); permite obtener la dirección del equipo local.

InetAddress.getByName("Nombre del sitio") permite obtener la dirección del servidor web del sitio.

InetAddress.getAllByName("Nombre del sitio"); permite obtener un arreglo con las direcciones IP de los servidores web que atienden el sitio.
### Métodos de instancia

byte [] getAddress (); devuelve un arreglo de bytes de la dirección IP. (para transformar de byte a decimal Oxff & byte.

String getHostName (); devuelve el nombre del host.

String getHostAddress (); devuelve el ip del host.

boolean isMulticastAddress ();

