
# **Actividad 2.2**

Daniel Ruán, A01731921

## **Introducción**

Este reporte describe la actividad 2.2, en la cual se usan dos diferentes imágenes y se realiza el efecto de desenfoque.

En el programa se paraleliza la tarea para poder comparar el tiempo de ejecución con respecto a la tarea realizada sin el uso de threads. 

El resultado será generar 2 archivos .gif con los archivos generados.

## **Desarrollo:**
El desenfoque de una imagen puede considerarse como un tipo de filtrado de imagen. La clave de una imagen borrosa es la multiplicación en la matriz de imagen para cambiar su valor y repetir la multiplicación para cada uno de los píxeles, de esta manera se vuelve borrosa y no se observan los bordes. Este filtro que desenfoca también podría considerarse como pasa bajas, ya que permite que las frecuencias bajas entren y detengan las frecuencias altas, en este caso la frecuencia significa el cambio de valor de píxel.

En el código se escogerá el tamaño del filtro dependiendo de cuanto quiera desenfocar la imagen, porque entre más grande es el tamaño, habrá un promedio de un área más grande, por lo tanto tiende a aumentar el efecto "blurring".

En una imagen i x j, se hace una multiplicación de una matriz l x l para cada pixel en la matriz de la imagen. Por cada pixel que tenga la imagen, la multiplicación de matrices tendría una complejidad de tiempo general de O(n^5) donde el mejor caso es i=j=l.

La manera en que se procesan las matrices con paralelización sería dividiéndolas cada una en sub-matrices.

**Código**

```C++

```
### **Resultados:**

Al probar el programa con diferentes configuraciones en las matrices con fines de comparación, se concluyó que entre mayor es la dimensión de la matriz (filtro) el desenfoque será más notorio; cuando se aplicó una matriz 3x3 casi no se distinguía la diferencia, pero con una matriz 7x7 había una gran diferencia en el desenfoque. 

Imagen 700x700
Ejemplo de ejecución con la comparación de imagen original vs imagen desenfocada con la matriz 7x7:

![image](https://user-images.githubusercontent.com/93226207/202352980-737ec651-dd96-46cb-ba13-4e2e628a832a.png)


Imagen 2000x2000
Ejemplo de ejecución con la comparación de imagen original con imagen desenfocada haciendo uso de la matriz con mayor dimensión:

![image](https://user-images.githubusercontent.com/93226207/202352425-bdefee02-0e38-4324-8e23-55b1853a0425.png)

las demás imágenes resultantes con el diferente desenfoque que causaban matrices de diferentes tamaños se incluirán en la sección <>Code en archivos.gif (output700.gif y output2000.gif).


**Análisis de los procesos y tiempos de ejecución**

Con una imagen 700x700 la respuesta al usar más threads fue menos tiempo de ejecución, inversamente proporcional.

![image](https://user-images.githubusercontent.com/93226207/202337292-83e7666b-47d8-40af-9108-e1042a79c0e5.png)

Con una imagen 2000x2000, aunque se necesito más tiempo para procesar la imagen, la respuesta al usar más threads también fue menos tiempo de ejecución, siendo igual inversamente proporcional.

![image](https://user-images.githubusercontent.com/93226207/202337631-56a71f3b-90ed-4dfe-977a-54497b6c0985.png)


Únicamente se observó que el algoritmo no tiene muy buena respuesta cuando el tamaño del archivo es muy pequeño o demasiado grande (menos de 200 pixeles o mayor a 3000 pixeles), probablemente debido a los procesos, sin embargo, tiene buena escalabilidad frente al tamaño de los demás datos de entrada.