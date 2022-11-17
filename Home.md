
**Actividad 2.2**

Daniel Ruán, A01731921

**Introducción**

Este reporte describe la actividad 2.2, en la cual se usan dos diferentes imágenes (<700 pixeles por lado y >2000 pixeles por lado) y se realiza el efecto de desenfoque y rotación de la imagen.

En el programa se paraleliza la tarea para poder comparar el tiempo de ejecución con respecto a la tarea realizada sin el uso de threads. 

El resultado será generar 2 archivos .gif con los archivos generados. Dichos gifs contienen 20 imágenes cada uno.

**Desarrollo:**
El desenfoque de una imagen puede considerarse como un tipo de filtrado de imagen. La clave de una imagen borrosa es la multiplicación en la matriz de imagen para cambiar su valor y repetir la multiplicación para cada uno de los píxeles, de esta manera se vuelve borrosa y no se observan los bordes. Este filtro que desenfoca también podría considerarse como pasa bajas, ya que permite que las frecuencias bajas entren y detengan las frecuencias altas, en este caso la frecuencia significa el cambio de valor de píxel.

En el código se escogerá el tamaño del filtro dependiendo de cuanto quiera desenfocar la imagen, porque entre más grande es el tamaño, habrá un promedio de un área más grande, por lo tanto tiende a aumentar el efecto "blurring".

En una imagen i x j, se hace una multiplicación de una matriz l x l para cada pixel en la matriz de la imagen. Por cada pixel que tenga la imagen, la multiplicación de matrices tendría una complejidad de tiempo general de O(n^5) donde el mejor caso es i=j=l.

La manera en que se procesan las matrices con paralelización sería dividiéndolas cada una en sub-matrices.


**Resultados:**

Al probar el programa con diferentes configuraciones en las matrices con fines de comparación, se concluyó que entre mayor es la dimensión de la matriz (filtro) el desenfoque será más notorio; cuando se aplicó una matriz 3x3 casi no se distinguía la diferencia, pero con una matriz 7x7 había una gran diferencia en el desenfoque. 

Únicamente se observó que el algoritmo no tiene muy buena respuesta cuando el tamaño del archivo es muy pequeño o demasiado grande, probablemente debido a los procesos, sin embargo, tiene buena escalabilidad frente al tamaño de los demás datos de entrada.