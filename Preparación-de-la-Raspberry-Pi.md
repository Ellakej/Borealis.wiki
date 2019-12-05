### Preparando Raspbian
Para comenzar se necesita instalar un sistema operativo en la Raspberry Pi, se opto por usar Raspbian Buster, SO basado en Debian Buster. 
<br/>Se necesita descargar la imagen del SO [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) desde su pagina oficial.
<br/><br/>Una vez descargado debe cargarse en una microSD o tarjeta SD para su booteo en la Raspberry Pi, para ello se empleo el software [BalenaEtcher](https://www.balena.io/etcher/)<br/>
Con BalenaEtcher se selecciona la imagen .iso, la tarjeta microSD o SD y se inicia el proceso.
<br/><b>NOTA: ASEGURATE DE NO TENER NADA EN LA TARJETA MICROSD O SD, YA QUE SE FORMATEARA CON ESTE PROCESO</b>
<br/><br/> A partir de aquí habra 2 formas de configurar el sistema operativo, una con la __interfaz gráfica__ usando un raton, teclado y pantalla obligatoria, o de manera remota con la __terminal__ aprovechando la conexión SSH. Se recomienda la opción directa a SSH pero se explicaran las 2 maneras en esta guía.

1. [Interfaz Gráfica](#interfaz-gráfica)
2. [Terminal](#terminal)



### Interfaz Gráfica
La primera vez necesitaras un teclado y mouse ademas de un monitor y cable HDMI y/o RCA (dependiendo del modelo de la Raspberry Pi) para configurarlo gráficamente, después de deshabilitara la interfaz gráfica para ahorrar recursos y se creara una conexión SSH inalambrica para su control desde la PC o laptop <br/>

Coloca la tarjeta SD/MicroSD en la Raspberry Pi<br/>
Conecta la Raspberry Pi al monitor con el cable HDMI o RCA <br/>
Conecta la Raspberry Pi a una fuente de alimentacion con el cable Micro USB <br/>
Conecta el teclado y el Mouse a la Raspberry Pi mediante USB <br/>
Espera a que inicie el sistema operativo y configura el idioma, pais, nombre de usuario, etc... 

![escritorio](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/gui/img1.png)

<br/>Una vez que la configuracion inicial este finalizada y te encuentres en el escritorio abre la configuracion de la raspberry pi y activa la conexion SSH en la pestaña Interfaces <br/>

![ssh](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/gui/img.png)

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
![raspyconfig](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/gui/img3.png)
<br/><br/> Despues selecciona Desktop/CLI
![desktop](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/gui/img4.png)
<br/><br/> Finalmente selecciona Console Autologin, para evitar introducir la contraseña cada vez que se inicie la Raspberry Pi
![autologin](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/gui/img5.png)
<br/><br/> Cuando termines no olvides darle en Finalizar y aceptar el reinicio del sistema, la proxima vez que inicie el sistema ya sera directo a la linea de comandos.

<br/><br/>
### Terminal
Una vez terminado el flasheo del SO con Balena, retira la MicroSD/SD de la PC y vuelvela a introducir.
<br/>Una vez que lo reconozca la PC deberas crear 2 archivos, uno archivo llamado __SSH__ sin extension y el otro __wpa_supplicant.conf__ en la raiz de la MicroSD/SD, puede ser creado desde la terminal con el comando touch o con la interfaz gráfica de tu PC
<br/>
````
touch ssh
````
````
touch wpa_supplicant.conf
````
![archivos](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/terminal/createarch.png)
<br/>El archivo llamado SSH solo habilitara el ssh durante el inicio de la raspberry sin necesidad de usar la interfaz gráfica de la misma para habilitarlo, mientras que en el wpa_supplicant.conf si que debemos editarla y colocar los datos de la red wifi a la que se conectara, de este modo
````
country=mx
update_config=1
ctrl_interface=/var/run/wpa_supplicant

network={
 scan_ssid=1
 ssid="SSID de la red"
 psk="Contraseña de la red"
}
````
![codigo](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/terminal/wpaconf.png)

<br/>Donde _country_ se refiere al país de procedencia, esto es porque algunos paises usan diferentes frecuencias para operar con wifi, el código se extrae de la [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements)
<br/>SSID es donde ira la SSID de tu red
<br/>Y también se sustituye por la contraseña en psk
<br/><br/>Una vez hecho eso retira la MicroSD/SD de la PC e introdúcela en la Raspberry Pi. 
<br/>La primera vez tardara un poco y se reiniciara, es porque esta expandiendo los archivos, pero cuando este listo debe conectarse automáticamente a la red wifi con el que se configuro el wpa_supplicant, así que con la PC conectada a la misma red deberas descargar y usar una herramienta llamada [Wireshark](https://www.wireshark.org/download.html) para escanear los dispositivos conectados a tu red.

![wiredesc](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/terminal/wiredown.png)

<br/><br/>Con el wireshark descargado e instalado, ábrelo y deja escanenando el wifi, si no detecta la raspberry pi, es posiblemente porque el handshake ya ocurrió y la raspberry pi no esta enviando ni recibiendo paquetes de internet, por lo que deberías desconectar y volver a conectar la raspberry pi hasta que aparezca el handshake en el wireshark y muestre su dirección IP.

![wirescan](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/terminal/wirescan.png)

<br/><br/>Con la IP lista necesitamos realizar una conexion SSH con la Raspberry Pi usando el siguente comando desde la terminal (Mac OS X / Linux)
````
ssh pi@"direccion IP"
````
Donde "direccion IP" __sin comillas__ se sustituye por la IP de la Raspberry Pi que obtuviste al escanear tu red con Wireshark
<br/>Al introducir el comando preguntara si deseas guardar la IP a la lista de hosts conocidos, solo debes escribir 'yes' tal cual (sin comillas simples)
<br/><br/>Y finalmente introduce la contraseña por defecto __raspberry__ para iniciar sesion.
<br/>Observaras el prompt de la Raspberry Pi

![piprompt](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/terminal/sshcon.png)

<br/><br/>Una vez que estes en el prompt es necesario hacer la configuracion inicial. 
<br/>Para comenzar cambia la contraseña de la Raspberry Pi escribiendo
````
passwd
````
Tras introducir este comando te preguntara por la contraseña actual, la cual es __raspberry__, y despues que repitas 2 veces la nueva contraseña, __elige una que no olvides__.

<br/>Con la nueva contraseña lista, habra que configurar la Raspberry Pi para que no inicie la sesion grafica al encender, asi como activar el I2C, Camara, Serial, etc...
<br/>Escribe
````
sudo raspi-config
````
Te abrira un panel como este

![raspiconf](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/terminal/raspi1.png)

<br/><br/>Selecciona **Interfacing Options**
<br/>En el siguiente menu selecciona y activa **Camera**, **I2C**, **Serial** y **Remote GPIO**

![confactiv](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/terminal/raspi2.png)

<br/><br/>Regresa al menu principal y ahora ve a Boot Options y selecciona Desktop/CLI
![desktop](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/gui/img4.png)
<br/><br/>Y selecciona Console Autologin
![autologin](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/gui/img5.png)
<br/><br/>Finalmente selecciona la opcion __Finish__ y acepta cuando te pregunte si deseas reiniciar.

![rebootpi](https://github.com/Ellakej/Rover_Explorer/blob/master/assets/initraspy/terminal/raspi3.png)

<br/>¡Ya esta lista la Raspberry Pi para trabajar!