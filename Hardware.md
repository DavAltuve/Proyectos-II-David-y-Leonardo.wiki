# Hardware
Para el acondicionamiento y la adquisición de las señales, cómo para el manejo de los motores se dispuso de una circuitería con la que fue posible el desarrollo del scanner 3D. Se usaron 4 circuitos para el manejo de toda la electrónica del proyecto, 2 de acondicionamiento (Digital y analógico), un regulador a 3V y un amplificador inversor.

## Acondicionamiento para canales analógicos
Se dispuso de un [LM324](http://www.ti.com/lit/ds/symlink/lm124-n.pdf) para acondicionar los canales analógicos, colocados como seguidores de voltaje para desacoplar las impedancias de los sensores y el microprocesador. Posteriormente todas las salidas fueron reforzadas con un arreglo de resistencias y un diodo Zener 3 voltios (BZX55C10) para protección. 
![Circuito de acondicionamiento analógico](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/CanalDeAdquisicionAnalog.png)

  ![Integradi LM324](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/LM324.png)
  ![Montaje circuito de acondicionamiento analógico](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/MontCircuitAnalog.png)

## Acondicionamiento para canales digitales
En este caso se utilizó el [SN74LS04N](www.ti.com/lit/ds/symlink/sn74ls04.pdf) que contiene 6 inversores lógicos, y se dispuso de ellos en la siguiente configuración.

![Canal adquisición digital](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/CanalDeAdquisicionDig.png)
![SN74LS04](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/SN74LS04.png)
![Montaje Canal digital](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/MontCircuitDig.png)

## Regulador de voltaje
 Para regular a 3.3V se utilizó un regulador [LM317](www.ti.com/lit/ds/symlink/lm317.pdf) con la siguiente configuración.
![Regulador 3V](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/RegCirc.png)
![Montaje regulador 3V](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/RegMont.png)

## Amplificador inversor
Para el sensor FlexiForce A-201 se utilizó un amplificador [TL082](http://www.ti.com/lit/ds/symlink/tl082.pdf) en configuración inversor, para manejar la alimentación de -5 voltios que se utilizó en las terminales del FlexiForce. Cabe destacar que en la literatura se suele recomendar el uso del FlexiForce con resistencias de unos 5MΩ pero el TL084 no tiene un margen de ganancia lo suficientemente grande como para tener una resistencia de ese valor en la red de realimentación lo que le causa inestabilidad, por lo tanto se utilizó una resistencia de 100KΩ con la cual la sensibilidad fue mucho menor a la esperada. 
![Circuito de adquisición Flexi Force](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/FlexiForceCircuit.png)

![Tl082](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/TL082.png)
![Montaje FlexiForce](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/FlexiforceMont.png)

## Driver de motores
Para el manejo de los embobinados del motor 28byj-48, se utilizó un arreglo de transistores Darlington [ULN2003](www.ti.com/lit/ds/symlink/uln2003a.pdf),con el cual se pueden manejar todos los cuadrantes del motor de paso para hacer transiciones de medio paso o un paso. 

![ULN2003](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/ULN2003.png)
![Montaje ULN2003](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/ULN2003circuit.png)

## Sensores

### Flexiforce A-201
El [FlexiForce](https://cdn.sparkfun.com/datasheets/Sensors/Pressure/A401-force-sensor.pdf) es un sensor medidor de fuerza, también puede ser implementado en la medición de peso. Está basado en la tecnología de los sistemas micro-electromecánicos y opera bajo el principio del efecto túnel de esta manera cuando se ejerce una presión sobre su superficie, este disminuye su resistencia haciendo que el voltaje entre sus terminales aumente. 
![FlexiForce](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/FlexiImg.png)
![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/FlexiCaminos.png)

### Sensor Infarrojo SHARP
En esta implementación se utilizó el sensor [SHARP](www.sparkfun.com/datasheets/Components/GP2Y0A21YK.pdf) utilizado con una alimentación de 5 voltios, directamente adquirido por el circuito de acondicionamiento analógico. El infrarrojo por ser un sensor de proximidad, permitió realizar las mediciones de distancia de los puntos pertenecientes al objeto a escanear. El principio de funcionamiento es bastante sencillo, bastado en la reflexión de un haz de luz infrarroja. 

![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/SHARPsens.png)
![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/CurvaSharp.PNG)

### Optoacoplador
Para determinar cuando el motor ha girado 360 grados, fue necesario un encoder óptico que funcionó como un sensor lógico, que da un nivel de 5 voltios al interrumpir el haz de luz. 
![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/optocoupler.png)
![](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/OptoCircuit.png)

Ademas es importante destacar que en la carpeta de [Acondicionamiento](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/tree/master/Acondicionamiento) se encuentran todas las simulaciones realizadas en Multisim.