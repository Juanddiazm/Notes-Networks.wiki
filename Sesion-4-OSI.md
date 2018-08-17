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

#  Comparación de los modelos de referencia OSI y TCP/IP
Tres conceptos básicos para el modelo OSI: Servicios, Interfaces, Protocolos.

El modelo OSI como tal se planteo antes que los protocolos, es decir es bastante general. En contraste el modelo TCP/IP primero se planteron los protocolos y luego y luego el modelo en consecuencia no era util para describir otras redes.

El modelo OSI tiene 7 capas mientras que el modelo TCP/IP tiene 4.

# Una crítica al modelo y los protocolos OSI

## 1. Mala sincronización:
Llego tarde el modelo TCP/IP ya se venia usando en universidades e institutos de investigación.
## 2. Mala tecnología:
Habia un desvalance habían capas casi vacías y otras demasiado llenas.
Es un modelo muy complejo difícil de implementar e ineficiente en su operación.
## 3. Malas implementaciones:
Primeras implementaciones pesadas y lentas lo que dio mala imagen. En contraste TCP/IP tenia la imagen de ser parte de UNIX aunque no fue asi.
## 4. Mala política.
Se creia que OSI fue planteada por un grupo de burocratas gubernamentales que se imponia como estandar.

# Una crítica al modelo de referencia TCP/IP
* No diferencia con claridad los conceptos de servicios, interfaces y protocolos.
* No sirve para explicar o diseñar otras redes dado que no es nada general.
* Una de las capas la de enlace realmente es una interfaz.
* Mezcla la capa de red con la de enlace lo cual no es bueno.
* Muchos de los protocolos creados se desarrollaron dándole solución a una necesidad del momento es decir no hubo planificación a futuro y muchos fueron desarrollados por estudiantes lo que le quita mucho rigor al desarrollo.

