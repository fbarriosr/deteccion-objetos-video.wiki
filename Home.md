# Deteccion-objetos-video

El proyecto detección de plantas achicorias mediante video usa una arquitectura de red neuronal CNN Darknet 53


![](https://www.researchgate.net/publication/335865923/figure/fig1/AS:804106595758082@1568725360777/Structure-detail-of-YOLOv3It-uses-Darknet-53-as-the-backbone-network-and-uses-three.jpg)
![](https://miro.medium.com/max/490/1*tF1fK8-D5PVDb4khxvIH_g.png)
Arquitectura red CNN Darknet 53

Esta arquitectura fue compilada en un super computador con tarjetas gráficas (GPU). Por ende solo eliminaremos las 3 ultimas capas, para que detecte nuestras clases a identificar. 

Consideraciones para el proyecto:

* Evitar el sobre-ajuste:
Se recomienda tener 2 sets de imágenes, uno de entrenamiento (0.85 a 0.9) y otro de validación (0.15 a 0.1). Lo ideal es que las imágenes seleccionadas no sean muy similares (no se repitan), ya que eso haría que nuestra red **Memorizará** en vez de **Aprender**.  También es importante para mejorar los resultados en la clasificación es tener variedad en el objeto es decir distintas edades en la planta, vistas superiores como verticales, plantas con enfermedades etc etc.

* Usar GPU y no CPU:
Es un factor importante a considerar sobre todo en el entrenamiento, debido a que los tiempos de desarrollo pasan de horas (6) a  minutos (15) con un set de datos de 200 imágenes. Para esta labor se utilizó el servicio de Machine Learning de Google llamado **Colab**, este es sin costo y por el momento es suficiente para el proyecto.

 




