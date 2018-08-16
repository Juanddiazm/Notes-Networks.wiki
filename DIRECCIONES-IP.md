# DIRECCIONES IP
## Direcciones classfull
Dividida en 2 partes: 1 para identificar la red y la otra para identificar el equipo.

### Mascara de red: 
Usada para identificar que equipos se encuentran dentro de una misma red.

# DNS: Domain Name System

## Espacio de dominio
Estructura arbolar donde el nodo padre o dominio tiene sub-dominios o hijos por ejemplo el dominio edu y el subdominio icesi (icesi.edu).

## INETADDRESS
La clase InetAddress en Java permite trabajar con direcciones IP y con DNS de forma sencilla. Permite hacer referencia aun equipo en un red. Pero no un intercambio de información.

## FACTORY METHODS 
### Metodos esticos
InetAddress.getLocalHost(); permite obtener la dirección del equipo local.

InetAddress.getByName("Nombre del sitio") permite obtener la direccion del servidor web del sitio.

InetAddress.getAllByName("Nmbre del sitio"); permite obtener un arreglo con las direcciones IP de los servidores web que atienden el sitio.
### Métodos de instancia

byte[] getAddress(); devuelve un arrego de bytes de la direccion IP. (para transformar de byte a decimal Oxff & byte.

String getHostName(); devuelve el nombre del host.

String getHostAddress(); devuelve el ip del host.

boolean isMulticastAddress();

