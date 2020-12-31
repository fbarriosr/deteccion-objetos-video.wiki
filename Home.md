# Deteccion-objetos-video

El proyecto detección de plantas achicorias mediante video usa una arquitectura de red neuronal CNN Darknet 53
### Arquitectura red CNN Darknet 53
![](https://datascients.s3.amazonaws.com/deep/img/darknet53.png)

### Detalle de las capas en la red CNN Darknet 53
![](https://datascients.s3.amazonaws.com/deep/img/darknet53_detalle.png)


Esta arquitectura fue compilada en un super computador con tarjetas gráficas (GPU). Es una red compleja que detecta sombras, texturas, bordes etc etc. Para nuestro trabajo necesitamos eliminar las 3 ultimas capas y entrenar desde ese checkpoint en adelante. 

Consideraciones para el proyecto:

* **Evitar el sobre-ajuste**:
Se recomienda tener 2 sets de imágenes, uno de entrenamiento (0.85 a 0.9) y otro de validación (0.15 a 0.1). Lo ideal es que las imágenes seleccionadas no sean muy similares (no se repitan), ya que eso haría que nuestra red **Memorizará** en vez de **Aprender**.  También es importante para mejorar los resultados en la clasificación tener variedad en el objeto, es decir por ejemplo en el caso de un planta tener distintas edades, vistas superiores como verticales, plantas con enfermedades etc etc.

* **Usar GPU y no CPU**:
Es un factor importante a considerar sobre todo en el entrenamiento, debido a que los tiempos de desarrollo pasan de horas (6) a  minutos (15) con un set de datos de 200 imágenes. Para esta labor se utilizó el servicio de Machine Learning de Google llamado **Colab**, este es sin costo y por el momento es suficiente para el proyecto.


* **Balance en las clases**:
Lo ideal es tener porcentajes cercanos de imágenes para cada objeto a clasificar, es decir por ejemplo 300 imágenes para Achicoria, 303 para Tomates y 298 para Melones. Con esto evitamos que nuestra red sea sesgada en su clasificación, en decir que sea muy buena para clasificar un objeto por sobre otro.

* **Imagenes**:
Se debe evitar imágenes incompletas en los bordes, es decir 1/4 de achicoria o imágenes cortadas. Se recomienda imágenes completas variadas. 
 
# Resultados

Se entreno la red con 300 imágenes aproximadamente y se clasifica 1 sola clase (Achicoria). Los resultados aparecen en las 2 siguientes imágenes y en un video.
![](https://datascients.s3.amazonaws.com/deep/img/img_a.png)

![](https://datascients.s3.amazonaws.com/deep/img/img_b.png)

[Video](https://datascients.s3.amazonaws.com/deep/data/output-mah01277_GcfNiHKR.mp4)
### Comentarios:
* La red detecta las achicoria sin problemas, es probable que al cambiar de vista superior a una vista lateral la red le cueste identificar la planta. Por ende es necesario agregar esas imágenes en la etapa de entrenamiento.
* Se cumple el objetivo en esta etapa del proyecto. Se recomienda plantearse como objetivo la identificación de malezas y sus tipos, como de otro objeto de interés en la parcela (por ejemplo una pala o rastrillo)
