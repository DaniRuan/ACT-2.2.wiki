
# **Actividad 2.2**

Daniel Ruán, A01731921

## **Introducción**

Este reporte describe la actividad 2.2, en la cual se usan dos diferentes imágenes de diferentes tamaños y se realiza el efecto de desenfoque.

En el programa se paraleliza la tarea para poder comparar el tiempo de ejecución con respecto a la tarea realizada sin el uso de threads. 

El resultado será generar 2 archivos .gif con los archivos generados.

## **Desarrollo**
El desenfoque de una imagen puede considerarse como un tipo de filtrado de imagen. La clave de una imagen borrosa es la multiplicación en la matriz de imagen para cambiar su valor y repetir la multiplicación para cada uno de los píxeles, de esta manera se vuelve borrosa y no se observan los bordes. Este filtro que desenfoca también podría considerarse como pasa bajas, ya que permite que las frecuencias bajas entren y detengan las frecuencias altas, en este caso la frecuencia significa el cambio de valor de los pixeles.

En el código se escogerá el tamaño del filtro dependiendo de cuanto quiera desenfocar la imagen, porque entre más grande es el tamaño, habrá un promedio de un área más grande, por lo tanto tiende a aumentar el efecto "blurring".

En una imagen i x j, se hace una multiplicación de una matriz l x l para cada pixel en la matriz de la imagen. Por cada pixel que tenga la imagen, la multiplicación de matrices tendría una complejidad de tiempo general de O(n^5) donde el mejor caso es i=j=l.

La manera en que se procesan las matrices con paralelización es dividiéndolas cada una en sub-matrices.

**Código:**

```C++
/*
Actividad 2.2, efecto blurring
*/

#include <string>
#include <iostream>
#include <cmath>
#include <vector>
#include <omp.h>
#define NUM_THREADS 100 //cantidad de procesos (threads)
using namespace std;

//función que crea el filtro (Matriz)
int filter_matrix(unsigned char* imagen, long ancho, long alto, int posicion, int filterSize)
{
   int prom = 0;
	 int fila = 0;
	 int p_vt = 0;
	 int pixel = 0;

   for (int i = -filterSize; i <= filterSize; i++)
	 {
      p_vt = posicion + i * ancho;
      if (p_vt  >= 0 && p_vt <= alto*ancho)
			{
         fila = (int)(p_vt / ancho);
         for (int j = -filterSize; j <= filterSize; j++)
				 {
            pixel = p_vt + j;

            if (pixel >= (fila * ancho) && pixel <= ((fila + 1) * ancho - 1))
						{
               prom += imagen[pixel];
            }
         }
      }
   }
   prom = prom / (pow((2 *filterSize  + 1),2));
   return prom;
}

//función para aplicar desenfoque a la imagen
void blurring(int filterSize, int num)
{
	 FILE *inputImage, *outputImage, *reads;
   string in = "input" + to_string(num) + ".bmp";
   inputImage = fopen(in.c_str(),"rb");          //input
   string out = "output" + to_string(num) + "blur" + ".bmp";
   outputImage = fopen(out.c_str(),"wb");    //output
   long width;
   long height;
   unsigned char b, g, r;

   unsigned char xx[54];
   for(int i=0; i<54; i++)
	 {
   	xx[i] = fgetc(inputImage);
   	fputc(xx[i], outputImage);
   }

   width = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
   height = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];

   unsigned char* originalVec = (unsigned char*)malloc(width*height*3*sizeof(unsigned char));
   unsigned char* blurVec  = (unsigned char*)malloc(width*height*3*sizeof(unsigned char));
   unsigned char* original_G  = (unsigned char*)malloc(width*height*sizeof(unsigned char));
   unsigned char* original_R = (unsigned char*)malloc(width*height*sizeof(unsigned char));
   unsigned char* original_B = (unsigned char*)malloc(width*height*sizeof(unsigned char));
   unsigned char* blurGreen = (unsigned char*)malloc(width*height*sizeof(unsigned char));
   unsigned char* blurRed = (unsigned char*)malloc(width*height*sizeof(unsigned char));
   unsigned char* blurBlue = (unsigned char*)malloc(width*height*sizeof(unsigned char));


   int n = 0;
   while(!feof(inputImage))
	 {
         originalVec[n] = fgetc(inputImage);
         n++;
   }

   int j = 0;
   for(int i = 0; i < width*height*3; i+=3)
	 {
      original_B[j] = originalVec [i];
      original_G[j] = originalVec [i + 1];
      original_R[j] = originalVec [i + 2];
      j++;
   }
   for(int i = 0; i < width*height; i++)
	 {
      blurBlue[i] = filter_matrix(original_B, width, height, i, filterSize);
      blurRed[i] = filter_matrix(original_R, width, height, i, filterSize);
      blurGreen[i] = filter_matrix(original_G, width, height, i, filterSize);
   }

   j = 0;
   for(int i = 0; i < width*height*3; i += 3) //se crea nueva imagen
	 {
      blurVec[i] = blurBlue[j];
      blurVec[i + 1] = blurGreen[j];
      blurVec[i + 2] = blurRed[j];
      j++;
   }

   for(int i = 0; i < width*height*3; i++)
	 {
      fputc(blurVec [i], outputImage);
   }

   fclose(inputImage);
   fclose(outputImage);
}


int main()
{
   omp_set_num_threads(NUM_THREADS);
   #pragma omp parallel
   for (int i = 0; i < 3; i++)
	 {
      blurring(7, i+1);
   }
   return 0;
}

```
### **Resultados**

Al probar el programa con diferentes configuraciones en las matrices con fines de comparación, se concluyó que entre mayor es la dimensión de la matriz (filtro) el desenfoque será más notorio; con una matriz más grande había una gran diferencia en el desenfoque a diferencia de emplear una pequeña como por ejemplo de 3x3, con la cual casi ni se notaba la diferencia con la imagen original. 

Imagen 700x700
Ejemplo de ejecución con la comparación de imagen original vs imagen desenfocada:

![image](https://user-images.githubusercontent.com/93226207/202352980-737ec651-dd96-46cb-ba13-4e2e628a832a.png)


Imagen 2000x2000
Ejemplo de ejecución con la comparación de imagen original con imagen desenfocada haciendo uso de la matriz con mayor dimensión:

![image](https://user-images.githubusercontent.com/93226207/202352425-bdefee02-0e38-4324-8e23-55b1853a0425.png)

las demás imágenes resultantes con el diferente desenfoque que causaban matrices de diferentes tamaños se incluirán en archivos.gif en la sección <>Code (output700blur.gif y output2000blur.gif).


**Análisis de los procesos y tiempos de ejecución:**

Con una imagen 700x700 la respuesta al usar más threads fue menos tiempo de ejecución, entonces se considera inversamente proporcional la cantidad de threads respecto al tiempo.

![image](https://user-images.githubusercontent.com/93226207/202337292-83e7666b-47d8-40af-9108-e1042a79c0e5.png)

Con una imagen 2000x2000, aunque se necesito más tiempo para procesar la imagen, la respuesta al usar más threads también fue menos tiempo de ejecución, siendo igual inversamente proporcional.

![image](https://user-images.githubusercontent.com/93226207/202337631-56a71f3b-90ed-4dfe-977a-54497b6c0985.png)


Únicamente se observó que el algoritmo no tiene muy buena respuesta cuando el tamaño del archivo es muy pequeño o demasiado grande (menos de 200 pixeles o mayor a 3000 pixeles), probablemente debido a los procesos, sin embargo, tiene buena escalabilidad frente al tamaño de los demás datos de entrada.