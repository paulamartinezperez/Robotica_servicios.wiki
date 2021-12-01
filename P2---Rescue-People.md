## OBJETIVOS
El objetivo de esta practica es implementar la lógica que permite a un drone reconocer los rostros de las personas perdidas y guardar sus ubicaciones para realizar una posterior maniobra de rescate.
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/rescue_people.png)  

## PASOS A SEGUIR  
### Moverse hasta las coordenadas de rescate  
El enunciado nos da los siguientes datos:  
```
     Safety boat is located at 40º16’48.2” N, 3º49’03.5” W. 
     While survivors are known to be close to 40º16’47.23” N, 3º49’01.78” W.
```
Sabiendo esto, vamos a convertir primero estas coordenadas en forma de latitud y longitud. Cuando tengamos esto, vamos a buscar una factor que multiplicaremos a la latitud correspondiente y otro factor que multiplicaremos a la longitud correspondiente para que nos de la posición a la que tenemos que mandar el drone para empezar a buscar personas. 
Una vez tengamos esas coordenadas con la función **HAL.takeoff(height)** levantaremos el drone hasta la distancia puesta en _height_ , en mi caso 2 y con la función **HAL.set_cmd_pos(x, y, z, az)** mandaremos el drone a las coordenadas x, y calculadas anteriormente.  
### Moverse por la zona 
Una vez estamos en la zona tenemos dos opciones pare recorrerla, hacer una espiral desde el centro o hacer un barrido que nos recorra toda la zona, en mi caso he escogido la segunda opción.  
Para hacer esta, tenemos que delimitarla, en mi paso use rescue_x_min, rescue_x_max, rescue_y_min y rescue_y_max. Cuando el drone esté dentro de esta zona siempre va a continuar recto, en cuanto llegue al limite, va a girar 90 grados en el sentido correspondiente, avanzar "x" distancia y volver a girar 90 grados en el sentido correspondiente para ubicarse de manera que pueda volver a continuar recto. Podemos ver gráficamente el resultado en la siguiente imagen:  
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/recorrido_barrido.png)
### Reconocimiento de personas  
Para esta parte vamos a cargar con la función de opecv **CascadeClassifier** el fichero _haarcascade_frontalface_default.xml_ el cual usaremos para reconocer caras. Una vez tengamos esto, vamos a ir pasando a la función creada para reconocer caras la imagen que está viendo la cámara en cada momento (primero pasaremos la imagen a escala de grises) y comprobando si reconoce algún rostro o no, para esto, tenemos que por cada imagen ir girandola 90 grados por si la imagen se encuentra rotada para que reconozca el rostro. 

## RESULTADOS  
He subido un video de la ejecución en el siguiente enlace (grabación pantalla) : [pincha aqui](https://youtu.be/7OJCvsoJ3Cg)
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/youtube_ordenador.png)

Otro video de la ejecución en el siguiente enlace (grabación móvil) : [pincha aqui](https://youtu.be/KjF6beufb5k)
![](https://github.com/paulamartinezperez/Robotica_servicios/blob/main/imagenes/youtube_movil)

