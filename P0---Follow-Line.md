
## OBJETIVOS
La primera practica que vamos a hacer es el "Follow Line". El objetivo de esta es que un coche de formula 1 consiga hacer un circuito entero de forma autónoma con la ayuda de la linea roja dibujada en toda la pista  
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/F1-follow-line.png)
## PASOS 
### Filtro de la imagen
Nuestro coche cuenta con una cámara, la cual nos muestra lo que ve delante. En nuestro caso sería la pista de F1.  
Para poder filtrar la imagen y solo quedarnos con la linea dibujada en el suelo, que es lo que nos interesa, vamos a filtrar la imagen, de tal manera, que eliminamos el resto.   
Esto lo vamos a hacer creando una máscara ajustando los rangos de los colores a valores que en hsv que solo contengan el color rojo. El siguiente paso es eliminar el ruido y re escalar la imagen , ya que no queremos que el contorno que coja sea el más cercano al coche, sino un poco más lejos para que este no oscile tanto.  
El resultado es el siguiente:  
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/f1-filtro-color.png)

### Controlador 
Como último paso, una vez que tenemos ya el contorno de la linea de la pista vamos a ver en que parte de la imagen está situado, esto nos va a servir para las curvas, ya que si por ejemplo, nuestra linea está en el lado derecho, es que en nuestra pista hay una curva hacia ese lado, en cambio si se encuentra en el centro de la imagen, es que la pista es en linea recta.   
Para controlar esto con el coche autónomo,hemos creado una máquina de estados, la cual esta dividida en 3 rectangulos; uno esta formado por el centro de la imagen, el siguiente por los lados intermedios y por último por las esquinas de la imagen, dependiendo de que caso esta se crearon 3 controladores distintos. En el primer caso solo le mandamos velocidad a V (Velocidad lineal), en el segundo caso, V (Velocidad lineal) lo mantenemos constante pero W (velocidad angular) creamos un controlador P y por último en los extremos creamos un controlado PD para la W (velocidad angular) y constante V (Velocidad lineal)

## Resultado
El siguiente enlace lleva al video del resultado de la practica: [pulsa aqui](https://www.youtube.com/watch?v=Dm_eZvxL28s)