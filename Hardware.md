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


