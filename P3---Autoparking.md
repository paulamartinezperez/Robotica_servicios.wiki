## OBJETIVOS  
El objetivo de esta práctica es implementar la lógica de un algoritmo de navegación para un vehículo automatizado. El vehículo debe encontrar una plaza de aparcamiento y estacionarse correctamente.   
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/autoparking.png" width="700">
</p>  

## PASOS A SEGUIR 
Para afrontar este ejercicio lo hemos dividido en 5 fases:
1. Encontrar espacio para aparcar
2. Ponerse a la altura del siguiente coche
3. Meter la parte trasera del coche en la plaza de aparcamiento 
4. Colocar y enderezar todo el coche dentro de la plaza 
5. Centrar coche    

    -------------------------------------------------------------------------------------------------------------------------------
Para la primera fase, he usado el láser del lado derecho, gracias a ese láser sabemos si tenemos un coche en la zona de estacionamiento o no. Para esto hemos hecho la siguiente aproximación: he recorrido el array del láser y si encontramos un obstáculo más cerca de 5 metros aumentamos el contador, sabremos que hay una plaza libre cuando este contador esté a 0. 
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Robotica_servicios/blob/main/1.gif" width="500">
</p> 
Cuando ya tenemos la plaza, lo que tenemos es que colocarnos al lado del coche siguiente, esto también lo podemos saber por el láser del lado derecho, ya que si hay un obstáculo más cerca de 5.5 vamos aumentando el contador creado, si esto supera más de 65, es decir un poco más del 30% de los datos del láser ( ya que este cuenta con 180  datos) es que estamos al lado del coche, por lo que debemos detenernos.  
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Robotica_servicios/blob/main/2.gif" width="500">
</p> 
La siguiente fase la podríamos hacer con cualquiera de los 3 láser, en mi caso lo hice con el mismo que usé anteriormente, pero con un cambio, ahora en vez de solo comandar velocidades lineales, también comandamos velocidades angulares.   
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Robotica_servicios/blob/main/3.gif" width="500">
</p> 
En la cuarta fase, vamos a enderezar el coche, es decir que el angulo sea 0, para esta fase también le vamos a mandar velocidades lineales y angulares, complementándolas, conseguiremos centrar el coche en la plaza.   
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Robotica_servicios/blob/main/4.gif" width="500">
</p> 
Por último, cuando ya tenemos el coche dentro, comprobando los dos láser, delantero y trasero, vemos si estamos muy pegados de alguno de los dos y si es el caso, pues centramos el coche en el centro de la plaza.   
<p align="center"> 
<img src="https://github.com/paulamartinezperez/Robotica_servicios/blob/main/5.gif" width="500">
</p>     

### MEJORAS
Una de las mejoras que he programado es la siguiente: si de repente aparece un obstáculo en el sitio, el coche tiene que parar en seco y sacar por el terminal un mensaje en el que dice que hay un obstáculo, esto se debe por ejemplo a que algún peatón interrumpa sin darse cuenta la ejecución del coche o por cualquier otro motivo de seguridad. En el siguiente enlace podemos ver un ejemplo : [video mejora](https://youtu.be/XkyPcHXxc5E)

## RESULTADOS    
He subido un vídeo de la ejecución en el siguiente enlace : [pincha aqui](https://youtu.be/wUETRZLL4lU)
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/video1_autoparking.png)

Otro vídeo de la ejecución en el siguiente enlace : [pincha aqui](https://youtu.be/aN1X_3okEoQ)
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/video2_autoparking.png)

Ultimo vídeo de la ejecución en el siguiente enlace: [pincha aqui](https://youtu.be/nLOYkkre_6E)

