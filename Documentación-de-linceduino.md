![](https://copy.com/XqObYvHGaYYQtUhB)
**Software**

Antes de nada tener un ordenador con ubuntu instalado.

Instalar en el las aplicaciones arduino, kst y Gtkterm, estas aplicaciones están en el centro de software.
Descripción de aplicaciones:

* Arduino: software para programar nuestro arduino Mega.
* Gtkterm: grabador y visualizador de comunicaciones por puerto serie, puerto por el que manda y recibe datos nuestro emisor y receptor de radiofrecuencia.
* KST: representador de datos en tiempo real a través de los datos recogidos en un fichero por Gtkterm.

En nuestro arduino además debemos de agregar una [librería](https://copy.com/7UgDyYrXebN3p6Am) para poder operar con nuestro lcd 20x4 (20 columnas 2 filas) de tipo I2C (sólo necesita 4 cables, 2 de alimentación y 2 de datos).
Para poder insertar la librería debes descomprimir la carpeta comprimida y copiarla en la carpeta Arduino/libraries de tu carpeta personal.

**Hardware**

Elementos físicos y conexionado: 
* Arduino.
* SD Shield.
* Emisor de radiofrecuencia: rojo (5v), negro (gnd), amarillo (pin 17 RX2), verde (pin 16 TX2). Este emisor y receptor se puede configurar su funcionamiento con el siguiente software ([http://ardupilot.com/downloads/?did=89](http://ardupilot.com/downloads/?did=89)) y la trasferencia de datos entre emisor y receptor se puede cambiar en el parámetro AIR SPEED, la hemos dejado en 16 Kbps, para aumentar el alcance de la emisión y recepción.
![](http://i.imgur.com/t4J0Y6sl.png)
* LCD I2C 20x4: GND (gnd), VCC (5v), SDA (pin 20), SCL (pin 21). 
* Pulsador de marcha con resistencia de 10 K en serie: pata de pulsador a 5V, la otra a pin 19, resistencia una pata a pin 19 y la otra a GND.
* Pulsador de paro con resistencia de 10 K en serie: pata de pulsador a 5V, la otra a pin 18, resistencia una pata a pin 18 y la otra a GND.
* Conmutador de grabación y resistencia de 10K: Conmutador común a pin 7, otra pata del conmutador a 5v, resistencia de 10 K a pin y la otra pata de la resistencia a GND.