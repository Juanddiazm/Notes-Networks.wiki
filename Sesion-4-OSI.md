# OSI (Interconexion de sistemas abiertos)
El modela hoy día es muy usado pero los protocolos no se usan ya.

## Capa física
* Aquí se realiza la transmisión de bits por el medio físico.
* Esta diseñada con interfaz mecánica, eléctrica y temporizadores.

## Capa de enlace de datos
Transforma los bits puros en una linea libre de errores de transmisión. Divide los datos en tramas o paquetes. Cuando se reciben los datos se envía una confirmación.

## Capa de red
* Su principal función es definir como enrutar los datos a su destino pertinente. También gestiona la congestión en la red.
* Sirve como paso de transición de los datos y hace compatible los datos en redes heterogéneas.
 
## Capa de transporte
* Recibe los datos los hace mas pequeños si es necesario y se asegura de que pasa de una capa a otra.
* Se encarga también de que los datos lleguen el orden que se enviaron.

## Capa de sesion
* Permite la conexión entre maquinas y de gestionar la transmisión de datos. 
* Se encarga de la sincronizacion y evitar que las maquines realicen acciones criticas al mismo tiempo.

## Capa de presentación
* Se encarga de comprobar la sintaxis y semántica de los datos ademas de definir la estructura de datos que se van a intercambiar.

## La capa de aplicación
* Posee protocolos (como HTTP) para realizar y recibir solicitudes en el World Wide Web.

# El modelo de referencia TCP/IP

