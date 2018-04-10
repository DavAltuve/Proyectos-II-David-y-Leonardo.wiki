# Fireware

En esta sección se procede a explicar la implementación de los codigos del microcontrolador (DemoQE) y del Arduino por lo que procedemos a dividirlo en dos partes.

## DemoQE
Se diseño una maquina de estados que permite realizar todas las tareas necesaria para el funcionamiento del escaner, esta maquina es la siguiente:

![Maquina de estados](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/Maquina%20de%20estados.PNG)

Como podemos observar tenemos cuatro estados los cuales explicaremos a continuación:
1. Esperar: En esta etapa el microcontrolador se encuentra esperando a que se oprima uno de los dos pulsadores que determinara a que estado pasara, puede pasar a pesar(oprimiendo el pulsador 2, PTD3) o a medir(oprimiendo el pulsador 1,PTA2).
2. Medir: En este estado se procede a realizar las medidas del objeto, mediante el canal 1 del Adc. Cabe destacar que se toman 5 muestras para luego ser promediadas para tener una medidas mas precisa, seguidamente se envía el valor promediado mediante el protocolo de comunicación establecido el cual se explicara mas adelante. 
3. Mover: Luego de realizar la medida se procede a enviar las señales de control al Arduino para que mueva los motores de paso y el servomotor, estas señales consisten en un pulso de 1ms el cual genera una interrupción en el Arduino ejecutando la tarea segun el pin donde se realice el pulso. Para el motor de paso se mandara el pulso por el pin PTC3 y para el servomotor por el PTC4. Se utiliza un contador para determinar cuando se manda el pulso al motor de paso y cuando se envía al servomotor, tomando en cuenta que cada 2050 pasos se completa una vuelta y se mueve el servomotor. Este estado puede pasar al estado medir (si no se han tomado todas las muestras del objeto) o a esperar si ya se termino de escanear.
4. Pesar: Consiste en realizar una medida por el canal 0 del Adc y enviarla a la computadora con el protocolo, luego de terminar el envío se regresa al estado de esperar.

### Protocolo de comunicación 
Para enviar los datos se procede a empaquetar los valores del sensor analogico (sharp y flexiforce) y digital(encoder) en una trama de tres Bytes, la manera de hacerlo es la siguiente:
