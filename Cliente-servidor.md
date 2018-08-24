## CLIENTE SERVIDOR
Una arquitectura en donde el cliente es en general un PC y el servidor es un espacio web que puede poseer bases de datos y/o aplicaciones, se conectan por medio de una red de comunicaciones.

El modulo Cliente es quien solicita el servicio y el modulo Servidor es quien provee el servicio.

## Proceso cliente
Se responsabiliza de:
Validar datos.
Manejo de interfaces (la de usuario y entre usuario y servidor).
Gestión de recursos locales.

Se considera un proceso activo.

## Proceso servidor
Se considera un elemento pasivo.
Se considera servidor a un equipo que poseea recursos que pueden ser solicitados y/0 realice algun proceso con los datos que envia.
Se responsabiliza a:
Gestionar solicitudes(Recepcion, ejecucion y despacho)
Gestionar la logica.
Back-end para tareas comunes.

Para manejar varios usarios a la vez el servidor cuenta con un control de concurrencia.
Evidentemente existe diversos servidores como de impresion, de archivos de bases de datos de trabajo en grupo, web entre otros.

## Arquitectura
Se maneja una arquitectura de dos niveles donde cada nivel se comporta de la forma cliente servidor y posee tres componentes basicos: Presentacion, procesamiento y datos. Los niveles son Codigo cliente de la aplicacion y servidor de bases de datos.
La presentacion la manipula el cliente, el procesamiento se realiza entre los dos y el almacenamiento en el servidor.

Es muy bueno en ambientes pequeño.

## Arquitectura de tres niveles
Introduce una tercera entidad (agente) entre el cliente y el servidor y se divide en tres: Capa de presentación de funcionalidad y de lógica de datos.
Función del agente es : limitar el numero de solicitudes al servidor de ser necesario, gestiona solicitudes, recolecta resultados y retorna respuesta al cliente.

Ventajas:No se requiere entender por parte el cliente y los cambios en back-end no afectan la presentacion.
Desventajas:Se requiere gestionar el trafico, hacer balanceo de carga.

## Arquitectura de N niveles:
El servicio se encuentra de diversos servidores es decir no hay un numero fijo de niveles. En cada nivel a una conexión de dos capas. El cliente obtiene respuesta después de la ejecución de n conexiones.

## Ventajas
Sistema abierto: permite la distribución de datos a través de las redes.
Heterogéneo: Ofrece diversos recursos acorde a las necesidades del usuario.

Interoperabilidad: Los componentes clave del cliente/servidor trabajan juntos.
Escalabilidad: Sencillo remplazo de componentes en cualquier nivel.
Adaptabilidad: Se puede modificar e incluir nueva tecnología.

## Desventajas: 
Puede no ser la solución para todo tipo de aplicaciones.
Puede ser mas costoso de lo esperado.

MECANISMOS INVOLUCRADOS EN CLIENTE SERVIDOR
1) Se debe conocer la ip de ambos agentes.
2) La parte del mensaje de distruye a traves de un puerto.
3) Se define si se necesita un envio seguro pero mas lento o uno rapido pero inseguro.
4)Se debe establecer el flujo de datos.
4) Establecer la concurrencia o no del sistema.

## PUERTO
Numero entre 0 y 65.536 que identica un proceso y se encarga de atenderlo. Por ejemplo ftp usa el 21. telnet el 23 y pueden estar habilitados en el mismo computador. Hace posible que se entre al proceso correcto.

Existen dos formas de asignacion de puertos. Univesal donde hay un rago fijo asociado a procesos mas usados. TCP/IP usa los primeros 1024 puertos. O asignacion dinámica donde se solicita un puerto que gestiona u otorga el sistema operativo. 

En internet se usan ambos.

## SOCKET
Conector de red que es el extremo de la comunicacion en ambas vias. Asociado a un numero de puerto. Es como el conector electrico de internet. 
Para crear un socket se necesita: 1) la direccion IP. 2) El puerto usado y el tipo de servicio (TCP u UDP)

Posee dos lados un lado de servidor: El servidor espera escuchando en el socket hasta que el cliente realiza una solicitud. El lado del cliente que cuenta con el host del server el puerto. 

## Solicitud de conexion con sockes
Servidor acepta. El servidor obtiene un socket de otro puerto. el servidor obtiene un socket nuevo para el nuevo puerto. Deja el original libre para seguir recibiendo solicitudes de otros usuarios.
## Establecimiento de la conexion
En el lado del cliente se crea un socket para conectarse con el servidor. Al cliente se le asigna un puerto local.

Despues de esto se pueden comunicar, escribiendo y leyendo en sus respectivos sockets.

# Sockets en java
Clase Socket diseñada para conectarse aun servidor, inicia el protocolo de intercambio de datos.
Clase ServerSocket usa un socket para escuchar y aceptar conexiones. Diseñada para escuchar esperando que el cliente se conecte para luego prestar el servicio.

Si se quiere establecer una conexion a web es mas apropiado usar la clase URL, URL Connection, Url Encoder.

## CLASE SOCKET
Para conectarse  aun host:
Socket conexion= new Socket(equipo, numeroPuerto);

El programador se encarga de la sincronizacion en la comunicacion, si es una aplicacion conocida se debe usar el orden de intercambio correcto y se propia la aplicacion debe coordinar el envio y recepcion.

## Constructores

Socket (String equipo, int numeroPuerto) throws IOException

El numero de puerto entre 1 - 655535
Socket (InetAddress direccion, int numeroPuerto) throws IOException;

Socket(String equipo, int numeroPuerto, inetAddress direccionLocal, int puertoLocal) throws IOException

Socket(InetAddress direccion, int puerto, InetAddress direccionLocal, int puertoLocalPort)throw  IOException


## Establecimiento de la conexion

Se debe establecer el puerto del sistema operativo por donde se recibirán los solicitudes, de no hacerse actuara de forma local sin conectarse a la red.

ServerSocket conexionServidor = new ServerSocket(8000);

Socket unSocket = conexionServidor.accept();
Una vez se enlaza el puerto es posible empezar a escuchar las conexiones usando accept() este devuelve un socket para abrir flujos de lectura o escritura.

## Aplicaciones cliente/servidor usando las clases socket y serversocket
A)Se establece un ServerSocket con su puerto.
B)Se usa el metodo accept() para escuchar las solicitudes.
C)Crear los flujos.
D)Realizar lo solicitado con el client.
E)Enviar resultados.

El cliente debe
A) Crear el socket con la direccion y el puerto.
B) Crear los flujos.
C) Enviar al servidor los datos que requiere procesar.
D) Recibir la respuesta.

# LA CAPA FÍSICA
A través de variaciones en la corriente o el voltaje como una funcion simple en el tiempo es posible transmitir señales que se interpretan matematicamente. Para esto usamos el analisis de Fourier.

## MEDIOS DE TRANSMISIÓN GUIADOS
Propósito es transportar bits de una maquina a otra. Cada medio de transmisión tiene características en términos de ancho de banda, retardo, costo y facilidad de instalación y mantenimiento.
### Medios magneticos
Una forma común transportar datos es guardando en medios magnéticos la información y luego transportarlos vía medio de transporte. Dado que hoy día se puede guardar muchísima información en estos medios y si el destino al que se lleva no es muy distante obtenemos un  medio de comunicación con una velocidad de transmisión muy elevado bastante económico.

## Par trenzado
El medio magnético tiene tiempos de retardos muy elevados se miden en minutos y horas.
El par trenzado es un medio antiguo de transmisión aun usado. Se caracteriza por que su interferencia es mínima debido a que esta trenzado. Se usa para transmisión de señales analógicos y digitales. El ancho de banda depende del ancho del cable y del los kilometros recorridos.

Debido a su adecuado desempeño y bajo costo, los pares
trenzados se utilizan mucho y es probable que se sigan utilizando durante varios años más.

Full-duplex: Ambas direcciones mismo tiempo, dos carriles.
Half-duplex: Cualquier dirección una a la vez.
Simplex: Solo una dirección.

## Cable coaxial

Este cable tiene mejor blindaje y mayor ancho de banda que los pares trenzados sin blindaje, por lo que puede abarcar mayores distancias a velocidades más altas.

Gracias a su construcción y blindaje, el cable coaxial tiene una buena combinación de un alto
ancho de banda y una excelente inmunidad al ruido

## Cable electrico

A través de cables de electricidad se puede realizar transmisión de datos.
las líneas eléctricas para la comunicación de baja velocidad durante varios años.

