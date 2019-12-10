Para poder hacer una comunicacion directa entre el rover y el dispositivo controlador evitando usar puntos de acceso externos, se decidio configurar un punto de acceso interno propio de la Raspberry Pi <br/><br/>

__NOTA: Para los que tengan Raspberry Pi sin modulo WiFi, tendran que usar una antena de red externa para configurar el punto de acceso, añadiendo mas espacio__

### Configurando el Punto de Acceso

El primer paso es darle una IP estatica a la Raspberry Pi, para hacer eso, edita `/etc/dhcpcd.conf`  y añade lo siguiente
````
#IP estatica para wlan0
interface wlan0
static ip_address=192.168.0.1/24
````
Y en caso de que tengas una Pi compatible con Ethernet, introduce tambien esto
````
#IP estatica para eth0
interface eth0
static ip_address=192.168.1.6/24
static routers=192.168.1.1
static domain_name_servers=192.168.1.1
````
