# Escaner 3D.

El proyecto consiste en el diseño e implementación de un escaner 3D como el que se muestra en la siguiente figura:

![Diseño del escaner](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/modelo%20escaner.jpeg)

Además se colocó un sensor de presión que permite medir el peso del objeto, dicho sensor se llama Flexiforce. A continuación se presenta un diagrama con los elementos que componen el proyecto:

El DemoQE se encarga de adquirir las medidas, procesarlas, enviarlas mediante un protocolo especifico y enviar señales de control al Arduino para manejar los motores.
El circuito de adquisición acondiciona la señal del Encoder, el sensor infrarojo (Sharp) y el sensor de presión, así como tambien generar una protección para las entradas del microcontrolador. 
El Arduino funciona como un esclavo, el cual maneja el control del Servomotor y del motor de paso segun las instrucciones del DemoQE.
Los demás elementos corresponden a los motores y sensores a utilizar.
Para facilitar la implementación del proyecto se dividió en tres etapas:
* [Hardware](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/wiki/Hardware)
* [Firmware](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/wiki/Fireware) 
* [Software](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/wiki/Software)