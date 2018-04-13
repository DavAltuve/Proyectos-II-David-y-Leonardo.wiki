# Software
Luego de adquirir los datos en el DemoQE se realizaron dos programas que permiten la recepcion de los datos (comunicacion serial), el almacenamiento en un archivo de texto y la representación en tres dimensiones del objeto. 

## Almacenamiento de Datos 
La recepción , de codificación y almacenamiento de los datos en la computadora, se hicieron mediante un [Codigo en Processing](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Codigo/Codigo_Escaner_Processing.pde), el cual consiste en la adquisición de los datos mediante comunicación serial con el microcontrolador, utilizando interrupciones o eventos en processing. Este evento se llama "serialEvent" y se encarga de ejecutar una serie de funciones cada vez que se recibe un dato por serial, en esta sección se garantiza la sincronia de los datos, es decir, que la trama comience con el byte definido como 0xF1, luego de eso se procede a decodificar los valores realizando las siguientes operaciones:

![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/ProtocoloD.PNG)

Luego de decodificar todos los valores se procede a almacenarlos en un archivo de texto en  formato .txt, cabe destacar que los datos almacenados son las coordenadas "x", "y" y "z" de cada elemento. Para esto se deben realizar una serie de operaciones matemáticas que permiten determinar esos puntos. Estas operaciones son las siguientes:

![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/Calculo.png)

Primero se comienza determinado el radio el cual equivale al valor de la medición por el coseno del angulo del servomotor menos la distancia a la que esta el centro del objeto, que en este caso es 10 cm, seguidamente se procede a determinar la altura del punto multiplicando el valor de la medición por el seno del angulo del servomotor. De esta manera tenemos la ubicación del punto en coordenadas cilindricas, se procede a transformarlas a cartesianas tomando en cuenta que conocemos el angulo del motor de pasos. Para esto se realizo la siguiente sección de codigo:

![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/Calculoc.png)

Finalmente se almacena estos datos en un archivo .txt. En el siguiente enlace se encuentran todos los archivos resultantes de las mediciones. [Archivos](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/tree/master/Resultado)

## Representación 3D 

Luego de tener todos los archivos de las mediciones realizadas, se implemento un programa en Matlab que leyera dichos archivos y realizara la representación 3D del objeto , así como también, una vista superior para observar mejor la forma captada. El código utiliza la funciones fopen para leer el archivo, luego texscan para almacenar los valores del archivo en una matriz A que luego con la función plot3 se procede a realizar la representación 3D del objeto y con la funcion plot se realiza la vista superior.

Este código se encuentra en el siguiente enlace.  [Código Matlab](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Codigo/Codig_Plot3D.m)