# LA CAPA FÍSICA
A través de variaciones en la corriente o el voltaje como una funcion simple en el tiempo es posible transmitir señales que se interpretan matematicamente. Para esto usamos el analisis de Fourier.

## MEDIOS DE TRANSMISIÓN GUIADOS
Propósito es transportar bits de una maquina a otra. Cada medio de transmisión tiene características en términos de ancho de banda, retardo, costo y facilidad de instalación y mantenimiento.
### Medios magneticos
Una forma común transportar datos es guardando en medios magnéticos la información y luego transportarlos vía medio de transporte. Dado que hoy día se puede guardar muchísima información en estos medios y si el destino al que se lleva no es muy distante obtenemos un  medio de comunicación con una velocidad de transmisión muy elevado bastante económico.

## Par trenzado
El medio magnético tiene tiempos de retardos muy elevados se miden en minutos y horas.
El par trenzado es un medio antiguo de transmisión aun usado. Se caracteriza por que su interferencia es mínima debido a que esta trenzado. Se usa para transmisión de señales analógicos y digitales. El ancho de banda depende del ancho del cable y del los kilómetros recorridos.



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

* A través de cables de electricidad se puede realizar transmisión de datos.
* Las líneas eléctricas para la comunicación de baja velocidad se usa desde hace ya varios años.
* La idea es que con el mismo cable conectar se pueda proveer electricidad al periférico y transferir datos.
* No es sencillo dado que los cables están diseñados para transmitir señales eléctricas, la frecuencia de las señales eléctricas y el cable en si atenúan la señal de datos.Mas aun las propiedades eléctricas del cableado varían de una casa a otra y al encender o apagar un electrodoméstico se crean rebotes de datos y crean ruido.
* Es práctico enviar por lo menos 100 Mbps a través del cableado eléctrico en el hogar mediante el uso de esquemas de comunicación que resisten las frecuencias dañadas y las ráfagas de errores.

## Fibra óptica

FTTH (Fibra para el Hogar, del inglés Fiber To The Home) posee tres componentes clave: la fuente de luz, el medio de transmisión y el detector.
El detector genera un pulso eléctrico cuando la luz incide en él. Un pulso de luz indica un 1 y la ausencia el 0.
En un extremo una fuente de luz en la otra un detector.
La fibra óptica cuenta con un principio físico a su favor que es la refracción que hace que los pulsos de luz reboten a través del cable.

**fibra multimodal**:Rebotan los pulsos de luz.

**Fibra monomodo**:La luz se propaga solo en linea recta.
![](https://www.monografias.com/trabajos108/transmision-fibra-optica/Diapositiva13.png)

Se utilizan dos tipos de fuentes de luz para producir las señales: LED y láseres semiconductores.
Para optimizar la longitud de onda se usan interferometros:
## Fabry-Perot

![](http://hyperphysics.phy-astr.gsu.edu/hbase/phyopt/imgpho/fp.png)

## Mach-Zehnder

![](https://i.stack.imgur.com/xQf5X.jpg)

El extremo receptor de una fibra óptica consiste en un fotodiodo, el cual emite un pulso eléctrico
cuando lo golpea la luz.

# Comparación entre la fibra óptica y el alambre de cobre

* La fibra puede manejar anchos de banda mucho mayores que el cobre.
* la fibra necesitan menos repetidores(cada 50 km en redes extensas).
* A la fibra no le afectan las sobrecargas de energía, la interferencia electromagnética ni los cortes en el suministro de energía ni las sustancias corrosivas en el aire.
* La fibra es delgada y ligera.
* La fibra se puede dañar con facilidad si se les dobla demasiado
* La interfaz de la fibra es mas costosa.
* Para la comunicación la fibra requiere dos fibras o dos bandas de frecuencia en una fibra.

# TRANSMISIÓN INALÁMBRICA
## El espectro electromagnético
El número de oscilaciones por segundo de una onda es su **frecuencia**, f, y se mide en Hz (en honor de Heinrich Hertz). La distancia entre dos máximos (o mínimos) consecutivos se llama **longitud de onda** y se designa en forma universal mediante la letra griega λ (lambda).
![](https://iie.fing.edu.uy/proyectos/esopo/wp-content/uploads/sites/3/2016/12/EMM-1024x482.png)

La mayoría de las transmisiones utilizan una banda de frecuencia relativamente estrecha. Concentran sus señales en esta banda estrecha para usar el espectro con eficiencia y obtienen tasas de datos razonables al transmitir con suficiente potencia.

Pero en algunos casos se utiliza una banda ancha, con tres variaciones
1. espectro disperso con salto de frecuencia
2. espectro disperso de secuencia directa
3. UWB (Banda Ultra-Ancha).

### Espectro disperso con salto de frecuencia
* El transmisor salta de frecuencia en frecuencia cientos de veces por segundo.
* Ofrece una buena resistencia al desvanecimiento multitrayectoria y a la interferencia de banda estrecha, ya que el receptor no se detendrá en una frecuencia dañada el tiempo suficiente como para detener la comunicación.
* Bluetooth es un ejemplo.
### Espectro disperso de secuencia directa
* Utiliza una secuencia de códigos para dispersar los datos sobre una banda de frecuencia ancha.
* Estas señales pueden recibir distintos códigos, un método conocido como CDMA (Acceso Múltiple por División de Código, del inglés Code Division Multiple Access)
* CDMA forma la base de las redes de telefonía móvil 3G y también se utiliza en sistemas GPS (Sistema de Posicionamiento Global, del inglés Global Positioning System).
### UWB (Banda Ultra-Ancha).
* Envía una serie de pulsos rápidos, los cuales varían sus posiciones para comunicar la información.
* Tiene el potencial para comunicarse a tasas altas.
* Puede tolerar una cantidad considerable de interferencia relativamente fuerte que provenga de otras señales de banda estrecha. 
## Radiotransmisión
Son fáciles de generar, pueden recorrer distancias largas y penetrar edificios con facilidad.
Algunas veces las ondas de radio pueden ser omnidireccionales.

Las propiedades de las ondas de radio dependen de la frecuencia. A bajas frecuencias, las ondas de radio cruzan bien los obstáculos, pero la potencia se reduce drásticamente a medida que se aleja de la fuente.

A frecuencias altas, las ondas de radio tienden a viajar en línea recta y rebotan en los obstáculos.

Este comportamiento indica que las ondas de radio pueden recorrer grandes distancias y, en consecuencia, la interferencia entre usuarios es un problema.

Por esta razón, es común que los gobiernos regulen estrictamente el uso de los radiotransmisores.

La difusión de radio AM utiliza la banda MF.
El ejército se comunica en las bandas HF y VHF.
![](https://slideplayer.es/5432402/17/images/39/Transmisi%C3%B3n+de+radio+%28a%29+En+las+bandas+VLF%2C+LF+y+MF%2C+las+ondas+de+radio+siguen+la+curvatura+de+la+tierra..jpg)

## Transmisión por microondas

* Por encima de los 100 MHz, las ondas viajan en línea recta y en consecuencia, se pueden enfocar en un haz estrecho. (TV por satélite).

* A diferencia de las ondas de radio a frecuencias más bajas, las microondas no pueden atravesar bien los edificios.

* En resumen, la comunicación por microondas se utiliza tanto para la comunicación telefónica de larga distancia, los teléfonos móviles, la distribución de la televisión y otros usos, que ha provocado una escasez de espectro.

* Las microondas son también relativamente económicas.

## Las políticas del espectro electromagnético

Para evitar el caos total, existen acuerdos nacionales e internacionales en cuanto a quién puede usar ciertas frecuencias.
Incluso cuando se haya asignado una parte del espectro para cierto uso se debe determinar qué empresa portadora puede utilizar qué frecuencias.

En la actualidad no se asignan frecuencias en lo absoluto. En vez de ello hay que dejar que todos transmitan a voluntad, pero que regulen la potencia utilizada de modo que las estaciones tengan un rango tan corto que no interfieran entre sí.

## Transmisión infrarroja
Se usan mucho para la comunicación de corto alcance.
El control remoto
de los televisores, grabadoras de video y estéreos utilizan comunicación infrarroja. Son relativamente direccionales, económicos y fáciles de construir, pero tienen un gran inconveniente: no atraviesan objetos sólidos.

## Transmisión por ondas de luz
La señalización óptica mediante láser es de naturaleza unidireccional, por lo que cada extremo necesita su propio láser y su propio fotodetector. Este esquema ofrece un ancho de banda muy alto a un costo muy bajo, además de ser relativamente seguro debido a que es difícil intervenir un haz tan estrecho.

Relativamente fácil de instalar

![](https://www.monografias.com/trabajos12/reina/Image754.jpg)

