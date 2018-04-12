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
* [Firmware](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/wiki/Firmware) 
* [Software](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/wiki/Software)

# Resultados
Las pruebas se realizaron con un cilindro y con un cubo, quedando el montaje de la siguiente manera:
![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/montcili.jpeg)
![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/montcili2.jpeg)
![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/montcubo.jpeg)

Se tomaron 2050 muestras por cada giro para obtener los siguientes resultados:
![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/Rcilindro3.PNG)
![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/Rcilindro5.PNG)
![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/Rcubo.PNG)

Cabe destacar que en la primera y ultima imagen se midieron tres niveles verticales y para la segunda se tomaron 5 niveles. Los resultados para la forma cilíndrica son aceptables, pero al momento de escaner el cubo nos encontramos con que la resolución del sensor infrarrojo no permitía captar bien la diferencia entre las escunas del cubo por lo que la figura se deformo en esas regiones.  

Ademas se probo con un cubo mucho mas grande y solo se tomo un nivel y se obtuvo lo siguiente:


![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/Rcua.PNG)
  

Como las dimensiones eran mas grandes (10cm cada lado) llegamos a la conclusión que uno de los posibles factores que genero la medida errónea del cubo pequeño era la resolución del sensor.
