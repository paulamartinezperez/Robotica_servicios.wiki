## OBJETIVOS
El objetivo de este ejercicio es implementar la lógica de un algoritmo de navegación para una aspiradora autónoma haciendo uso de la ubicación del robot. El robot está equipado con un mapa y sabe su ubicación actual en él. El objetivo principal será cubrir la mayor superficie de una casa utilizando el algoritmo programado.  
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/Vacumm-cleaner-portada.png)

## PASOS A SEGUIR
### Transformadas 
 Uno de los puntos que tenemos que abarcar en nuestro programa, es el cambio de coordenadas entre gazebo y nuestro mundo de rejilla. Para esto vamos a necesitar definir lo primero de cuantas filas y columnas queremos nuestra rejilla por la cual vamos a guiarnos para navegar.   
En mi caso cogí que estuviera formada por 34 filas y 34 columnas. Una vez tengamos esto, vamos a ir recorriendo la imagen pixel a pixel proporcionada en Unibotics para marcar en nuestra rejilla si hay un obstáculo en cada casilla o no. El resultado es el siguiente:  
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/rejilla.png)  
Una vez tengamos todo esto definido, vamos a coger diferentes puntos tanto en gazebo como en nuestra rejilla para conseguir las rectas para el cambio de coordenadas. Estas van a tener la siguiente forma: _**x = -a*x'+b**_ y _**y=c*y'+d**_, donde x' e y' son las posiciones en gazebo y x e y son las posiciones en la rejilla.  
Podemos conseguir estas rectas a través de geogebra, definiendo los puntos y buscando su ajuste lineal. En la siguiente imagen podemos ver un ejemplo de lo explicado ( D y E definen una recta y B y A otra).  
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/geogebra.png)

### Movimientos básicos   
En este ejercicio vamos a tener 2 movimientos básicos: girar 90 grados, dependiendo de la posición y de las casillas de alrededor, primero se intenta girar a la derecha y sino está la casilla de su derecha disponible, a la izquierda (algoritmo BSA) y el otro movimiento básico es continuar recto de 1 casilla a otra.  

#### Giro 90 grados   
Para definir el movimiento básico de giro, vamos a apoyarnos en el dato de la orientación del robot, la cual podemos conseguir con **HAL.getPose3d().yaw**. Sabiendo que los angulos del robot en el mapa son estos:  
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/ROBOT_GAZEBO.png)  
Podemos crear un bucle el cual hasta que aproximadamente (en mi caso con un error menor a 0.03), la posición proporcionada por **HAL.getPose3d().yaw** sea la posicion que queremos, la cual puede ser 0,-1.57,3.14,1.57 (dibujo anterior)
#### Continuar recto  
Para definir el movimiento básico de movimiento necesitamos la posición actual y su orientación, con esto vamos a mandarle al robot, dependiendo de su orientación que continué hacia delante, es decir si el robot está orientado hacia el norte, sería restarle 1 posición en x, en cambio si está orientado hacia el sur, seria sumarle una posición a x. En cambio, si está orientado hacia el oeste, tendríamos que restarle 1 posición a y y si estuviera orientado hacia el este, sumaríamos 1 posición a y.
### Algoritmo BSA   
El algoritmo BSA es el que vamos a usar para recorrer toda la casa, lo cual vamos a partir de lo siguiente:  
* El algoritmo sigue siempre reto hasta que encuentra un obstáculo o un lugar que ya ha visitado. Sino gira o a la derecha si es posible y si no lo es a la izquierda
* Cuando tenemos al rededor todas las celdillas visitadas, vamos a ir las no visitadas , las cuales llamaremos punto de retorno, vamos a decidir cual es esta casilla buscado está mas cerca de la que está nuestro robot ahora a través de la distancia euclidiana (algoritmo BFS)
 

![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/bsa.png)  
En la siguiente imagen vamos a ver la primera espiral que hace el robot en la casa, una vez acabe esta, va a usar el algoritmo BFS para ir a la siguiente zona.  
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/espiral.png)  
### Algoritmo BFS  
El algoritmo de búsqueda por anchura lo vamos a usar para ir desde la posición actual a la posición de retorno cuando en nuestro alrededor ya no tenemos ninguna celdilla libre (obstáculo real o obstáculo ficticio). Por lo que es algoritmo que vamos a programar es el siguiente.
1. Comprobamos que las celdillas que tenemos alrededor no son un obstaculo real
2. Las celdillas que no son obstaculo real de nuestro alrededor le calculamos la distancia euclídea con el punto de retorno, la que tenga menos distancia es nuestra siguiente posición
3. Nos movemos a la posición conseguida en el paso anterior, teniendo en cuenta la orientación y repetimos los pasos 1 y 2 hasta llegar a la casilla de retorno  
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/a27e73ed48ec29d9dced48e7e1aa911d.gif)  

## RESULTADOS
He subido un video de la ejecución en el siguiente enlace: [pincha aqui](https://youtu.be/HXB-rbOVdJg)
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/youtube.png)