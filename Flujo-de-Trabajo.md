### Flujo de Trabajo
Primero se necesita definir cuales seran los datos de entrada, el proceso y los datos de salida y comenzar a trabajar desde ahi. <br />
El dato principal de entrada es el objeto a buscar, este objeto se almacena como variable global que compara los objetos detectados por el modelo de inteligencia artificial, lo segundo es recibir datos de la camara; la camara de la raspy empezara a tomar capturas de lo que ve en un ciclo hasta que termine el proceso total (Encontrar el objeto), cada captura se rompera en un mapa de bits dentro de un arreglo, este arreglo se transmite a la PC por Wifi y en la PC se procesa con el modelo de inteligencia artificial para finalmente comparar los objetos de la imagen con el objeto a buscar, si lo encuentra entoces se detiene el programa de busqueda, si no, continua mandando ordenes de movimiento. <br />

<b> Bosquejo Rapido del funcionamiento</b>
![Bosquejo1](https://github.com/Ellakej/rover_finder/blob/master/assets/bosquejo1.png)