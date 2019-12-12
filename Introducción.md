### Breve Descripción
Se trata de un rover que tiene la tarea de encontrar 1 objeto en un área desconocida, implementando reconocimiento de objetos con inteligencia artificial decide si es el objeto o no, ademas de determinar por donde ir automáticamente, de esta manera se puede optar por usarlo manualmente o no.

### Historia
La idea del nombre actual __Borealis__ tiene un motivo justificado, este proyecto es considerado sucesor espiritual del proyecto __Aurora__ una red de Drones cuyo proposito era envios de productos a domicilio, gran parte de la arquitectura de dicho proyecto se reciclo para este proyecto, el nombre clave para el siguiente drone era Borealis, nombre que jamas se llego a ocupar, debido a que el proyecto __Aurora__ jamas vio la luz debido a limitaciones de personal y economicas.<br/><br/>
Sin embargo este rover ocupa muchas ideas de el proyecto __Aurora__ y en honor se decidio llamar __Proyecto Borealis__, ya que ocupara la idea de la red de drones __(Nexo)__ para obtener mas informacion sobre el terreno en tiempo real y servir como ayuda en caso de catastrofes. 

La idea es mantener 2 operaciones, una del lado del servidor y otra del lado del cliente, el cliente sera el Rover, este se dedicara en el envio de datos a enviar la imagen de la camara y/o datos de perifericos que en algun futuro se le pueda equipar, y recibir unicamente los datos de movimiento, ya sea de manera manual o automatizada y definida por el __Nexo__

Del lado del Cliente (Rover) se controlara por una aplicacion y desde ahi se gestionara el modo manual y con que controles conectarse, usando Bluetooth HID directamente al Rover y solo monitoreando el movimiento desde la aplicacion, la cual recibe datos desde el Rover con un punto de acceso WiFi propio.

La aplicacion tendra el modo de gestionar directamente el Nexo de una manera sencilla e intuitiva, permitiendo controlar mas de 1 rover automaticamente (visualizando unicamente los datos de los Rover) o controlar manualmente 1 Rover.

El modo automatico funciona operando AI desde el servidor y repartiendo la informacion por UMTS mediante OpenBTS, red denominada Nexo para proposito propio. <br/> 
Esta red __Nexo__ enviaria informacion a los rover, asi como a smarthphones conectados para supervisar los datos de la red de rovers