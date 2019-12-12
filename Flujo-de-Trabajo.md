En modo Automatico, una arquitectura de Servidor - Rover y opcionalmente Servidor - Smartphone o PC - Rover para el caso de monitoreo <br/>
En modo manual, una arquitectura de Smartphone - Rover para controlarlo

La idea es mantener 2 operaciones, una del lado del servidor y otra del lado del cliente, el cliente sera el Rover, este se dedicara en el envio de datos a enviar la imagen de la camara y/o datos de perifericos que en algun futuro se le pueda equipar, y recibir unicamente los datos de movimiento, ya sea de manera manual o automatizada y definida por el __Nexo__

Del lado del Cliente (Rover) se controlara por una aplicacion y desde ahi se gestionara el modo manual y con que controles conectarse, usando Bluetooth HID directamente al Rover y solo monitoreando el movimiento desde la aplicacion, la cual recibe datos desde el Rover con un punto de acceso WiFi propio.

La aplicacion tendra el modo de gestionar directamente el Nexo de una manera sencilla e intuitiva, permitiendo controlar mas de 1 rover automaticamente (visualizando unicamente los datos de los Rover) o controlar manualmente 1 Rover.

El modo automatico funciona operando AI desde el servidor y repartiendo la informacion por UMTS mediante OpenBTS, red denominada Nexo para proposito propio. <br/> 
Esta red __Nexo__ enviaria informacion a los rover, asi como a smarthphones conectados para supervisar los datos de la red de rovers