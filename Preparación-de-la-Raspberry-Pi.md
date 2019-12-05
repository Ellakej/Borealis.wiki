### Preparando Raspbian
Para comenzar se necesita instalar un sistema operativo en la Raspberry Pi, se opto por usar Raspbian Buster, SO basado en Debian Buster. 
<br/>Se necesita descargar la imagen del SO [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) desde su pagina oficial.
<br/><br/>Una vez descargado debe cargarse en una microSD o tarjeta SD para su booteo en la Raspberry Pi, para ello se empleo el software [BalenaEtcher](https://www.balena.io/etcher/)<br/>
Con BalenaEtcher se selecciona la imagen .iso, la tarjeta microSD o SD y se inicia el proceso.
<br/><b>NOTA: ASEGURATE DE NO TENER NADA EN LA TARJETA MICROSD O SD, YA QUE SE FORMATEARA CON ESTE PROCESO</b>
<br/><br/> A partir de aquí habra 2 formas de configurar el sistema operativo, una con la __interfaz gráfica__ usando un raton, teclado y pantalla obligatoria, o de manera remota con la __terminal__ aprovechando la conexión SSH. Se recomienda la opción directa a SSH pero se explicaran las 2 maneras en esta guía.

1. [Interfaz Gráfica](#interfaz-gráfica)
2. [Terminal](#termi)



### Interfaz Gráfica
La primera vez necesitaras un teclado y mouse ademas de un monitor y cable HDMI y/o RCA (dependiendo del modelo de la Raspberry Pi) para configurarlo gráficamente, después de deshabilitara la interfaz gráfica para ahorrar recursos y se creara una conexión SSH inalambrica para su control desde la PC o laptop <br/>

Coloca la tarjeta SD/MicroSD en la Raspberry Pi<br/>
Conecta la Raspberry Pi al monitor con el cable HDMI o RCA <br/>
Conecta la Raspberry Pi a una fuente de alimentacion con el cable Micro USB <br/>
Conecta el teclado y el Mouse a la Raspberry Pi mediante USB <br/>
Espera a que inicie el sistema operativo y configura el idioma, pais, nombre de usuario, etc... 

![escritorio](https://github.com/Ellakej/rover_finder/blob/master/assets/img1.png)

<br/>Una vez que la configuracion inicial este finalizada y te encuentres en el escritorio abre la configuracion de la raspberry pi y activa la conexion SSH en la pestaña Interfaces <br/>

![ssh](https://github.com/Ellakej/rover_finder/blob/master/assets/img.png)

<br/>Te pedira que reinicies, acepta y al reiniciar configura una tarjeta de red y conectala a una red WiFi (aqui es donde entra el punto de acceso).

</br> Ahora abre una sesion de terminal presionando __[Ctrl] + [Alt] + [F2]__, ingresa tu contraseña y despues revisa tu IP con el comando
```
hostname -I
```
Esa sera la IP necesaria para realizar una conexion remota.<br/><br/>
Falta deshabilitar el booteo con GUI para ahorrar recursos, para esto escribe
````
sudo raspi-config
````
Entraras a la Raspberry Pi Software Configuration Tool, ahi selecciona <b>Boot Options</b> </br>
![raspyconfig](https://github.com/Ellakej/rover_finder/blob/master/assets/img3.png)
<br/><br/> Despues selecciona Desktop/CLI
![desktop](https://github.com/Ellakej/rover_finder/blob/master/assets/img4.png)
<br/><br/> Finalmente selecciona Console Autologin, para evitar introducir la contraseña cada vez que se inice la raspberry pi
![autologin](https://github.com/Ellakej/rover_finder/blob/master/assets/img5.png)
<br/><br/> Cuando termines no olvides darle en Finalizar y aceptar el reinicio del sistema, la proxima vez que inicie el sistema ya sera directo a la linea de comandos.