# Fireware

En esta sección se procede a explicar la implementación de los codigos del microcontrolador (DemoQE) y del Arduino por lo que procedemos a dividirlo en dos partes.

## DemoQE
Se diseño una maquina de estados que permite realizar todas las tareas necesaria para el funcionamiento del escaner, esta maquina es la siguiente:

![Maquina de estados](https://github.com/DavAltuve/Proyectos-II-David-y-Leonardo/blob/master/Imagenes/Maquina%20de%20estados.PNG)

Como podemos observar tenemos cuatro estados los cuales explicaremos a continuación:
1. Esperar: En esta etapa el microcontrolador se encuentra esperando a que se oprima uno de los dos pulsadores que determinara a que estado pasara, puede pasar a pesar(oprimiendo el pulsador 2, PTD3) o a medir(oprimiendo el pulsador 1,PTA2).
2. 