# Firmware

En esta sección se procede a explicar la implementación de los códigos del microcontrolador (DemoQE) y del Arduino por lo que procedemos a dividirlo en dos partes.

## DemoQE
Se diseño una máquina de estados que permite realizar todas las tareas necesaria para el funcionamiento del escaner, esta máquina es la siguiente:

![Máquina de estados](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/Maquina%20de%20estados.PNG)

Como podemos observar tenemos cuatro estados los cuales explicaremos a continuación:
1. Esperar: En esta etapa el microcontrolador se encuentra esperando a que se oprima uno de los dos pulsadores que determinara a que estado pasará, puede pasar a pesar(oprimiendo el pulsador 2, PTD3) o a medir(oprimiendo el pulsador 1,PTA2).
2. Medir: En este estado se procede a realizar las medidas del objeto, mediante el canal 1 del Adc. Cabe destacar que se toman 5 muestras para luego ser promediadas para tener una medidas más precisa, seguidamente se envía el valor promediado mediante el protocolo de comunicación establecido el cual se explicará mas adelante. 
3. Mover: Luego de realizar la medida se procede a enviar las señales de control al Arduino para que mueva los motores de paso y el servomotor, estas señales consisten en un pulso de 1ms el cual genera una interrupción en el Arduino ejecutando la tarea según el pin donde se realice el pulso. Para el motor de paso se mandará el pulso por el pin PTC3 y para el servomotor por el PTC4. Se utiliza un contador para determinar cuando se manda el pulso al motor de paso y cuando se envía al servomotor, tomando en cuenta que cada 2050 pasos se completa una vuelta y se mueve el servomotor. Este estado puede pasar al estado medir (si no se han tomado todas las muestras del objeto) o a esperar si ya se termino de escanear.
4. Pesar: Consiste en realizar una medida por el canal 0 del Adc y enviarla a la computadora con el protocolo, luego de terminar el envío se regresa al estado de esperar.

### Protocolo de comunicación 
Para enviar los datos se procede a empaquetar los valores del sensor analógico (sharp y flexiforce) y digital(encoder) en una trama de tres Bytes, la manera de hacerlo es la siguiente:
![Protocolo](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/Protocolo.PNG)

El primer Byte corresponde a una mascara que inicia con la letra F, seguidamente del número de canales que se va a enviar, como solo se enviará un sensor a la vez se utilizará el valor 1. El próximo Byte comienza con dos ceros seguidamente del valor de dos sensores digitales, para nuestro proyecto solo se uso el encoder por lo que solamente cambiará un solo bit el otro siempre estará en cero, luego se colocan los 5 bits más significativo del valor leído por el Adc. Por ultimo el siguiente Byte tendrá un cero al inicio seguido de los 7 bits restantes del valor del Adc.

### Componentes
Los componentes que se añadieron al proyecto fueron los siguientes:
![Componentes](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/Componentes.PNG)
* AD1: Corresponde al modulo del conversor analógico digital el cual se configuró con dos canales, a una velocidad de conversión de 5.4us y utilizando los pines PTA0 para el canal 1 y PTA1 para el canal 0.
* AS1: Consiste en el modulo que permite la comunicación seria, se configura a una velocidad de 115200 bauidios.
* DIGITAL: Configura el pin PTD7 como entrada, para el sensor digital (encoder). 
* Leds: Los componentes Ledini y Ledpeso se colocaron para poder identificar en que etapa del proceso se encuentra la maquina de estado, sea midiendo los puntos del escaner o el peso del objeto.
* ArduinoPaso y ArduinoServo: Son pines de salidas que se configuraron para que generen los pulsos de 1ms que se explicaron anteriormente.
* Vuelta: Corresponde a un led que enciende cuando el encoder se encuentra bloqueado lo que permite determinar cuando se completa una vuelta.
* Comenzar y Pesar: son componentes configurados en los pulsadores antes explicados, los cuales generan una interrupción cuando son presionados y determinan si se pasa a los estados Medir o a Pesar.
### Código
En los siguientes enlaces se puede descargar el proyecto completo en Codewarrior o los archivos principales por separados:
[Proyecto Completo](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Codigo/EscanerCodeWarrior.rar), [main.c](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Codigo/main.c),[Events.h](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Codigo/Events.h) y [Events.c](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Codigo/Events.c)


## Arduino
Se utiliza el Arduino como un esclavo y solo se encarga de mover un paso los motores según sea la interrupción que reciba, es decir, cuando detecta un pulso por los pines 2 o 3 se genera una interrupción que ejecuta las funciones necesarias para mover el motor solicitado. Se utilizan los pines 2 y 3 ya que son los que permiten crear interrupciones en el Arduino Uno, dichas interrupciones se configuran utilizando la siguiente linea de código attachInterrupt(digitalPinToInterrupt(pinInt1),paso,RISING) , donde el primer parámetro corresponde al pin que se va a utilizar seguido de la función que se ejecutara cuando se detecte esa interrupción y por ultimo cuando ocurre, en este caso se quiere que sea cuando detecte un cambia de un estado bajo a uno alto (pulso de subida).

Las funciones definidas son las siguientes:
* Paso: se ejecuta cuando se detecta el pulso en el pin 2 y se encarga de mover el motor de paso un paso en sentido horario.
* PasoServo: se ejecuta cuando se detecta el pulso por el pin 3  y se encarga de mover 5 grados el servomotor.

El código implementado se puede descargar en el siguiente link. [Código Arduino](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Codigo/Codigo_Escaner_Arduino.ino), ademas el programa se comporta según el siguiente diagrama:
![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/diagramaArduino.PNG)