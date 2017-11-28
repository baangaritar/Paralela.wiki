# Paralelización de un Algoritmo de desenfoque Gaussiano

Para este repositorio se usó como lenguaje C y se usa la libería opencv (librería de programación para la computación visual), se parte del reconocimiento del algoritmo, y posterior aplicación en modo secuencial, luego usando POSIX Threads, Open MP y por último CUDA como herramientas para la paralelización y optimización en tiempo de ejecución del algoritmo de desenfoque gaussiano.

Para el algoritmo de desenfoque gaussiano se usaron diferentes tamaños de Kernel y se hicieron varias pruebas para el número de hilos que se utilizarían, en cada una de las implementaciones del algoritmo se intenta dividir la imagen segun la cantidad de hilos que se usarán para su procesamiento, además de esto, por el algoritmo de desenfoque gaussiano intentamos coger cada matriz rgb para la imagen y dependiendo del kernel hallár el promedio con sus vecinos y otorgar este valor al pixel de interés en cada uno de los casos, al final, se observa cómo el algoritmo es mucho más eficiente cuando usan más hilos, es decir, se divide la imagen en una cantidad suficiente de bloques para que su procesamiento sea más eficiente.

![](https://github.com/baangaritar/Paralela/blob/master/Sources/graph1.png)

Primero en el caso de POSIX Threads, la creación y manipulación de hilos, si bien es mucho más directa, y se tiene un control mucho mayor sobre los mismo, tiene un mayor grado de complejidad y los resultados a pesar de que mejoran respecto al uso de un solo hilo (secuencial), no son lo suficiente optimos comparados con las herramientas que se verán a continuación.

![](https://github.com/baangaritar/Paralela/blob/master/Sources/graph2.png)

Open MP, que es una de las API más utlizadas para el proceso de paralelización, añade concurrencia y simplifica, no solo en terminos de código sino en termino de uso de recursos el proceso de paralelización, pues aunque se arriesgue el control sobre cada uno de los hilos, se nota una diferencia sustación en terminos de uso del tiempo real de ejecución.

![](https://github.com/baangaritar/Paralela/blob/master/Sources/graph3.png)

Finalmente, CUDA, que es una herramienta que permite no hacer procesamiento paralelo en CPU, gastando recursos necesarios para otro tipo de procesos, sino entregandole esta tarea a la GPU directamente con algoritmos dedicados a la paralelización de procesos, almacenamiento de datos, memoria compartida facilitan mucho más esta tarea.

