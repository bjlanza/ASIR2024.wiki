# UD 6 Acceso remoto con VPN

## Ejercicio 4 - Servidor Radius con OpenVPN

### Enunciado  
Realiza un manual incluyendo capturas de pantalla de los pasos a seguir para realizar la instalación y configuración de un servidor Radius con OpenVPN. Comprueba el funcionamiento del servicio conectándote desde una máquina cliente al servidor VPN creado.  

### ¿Qué es el protocolo RADIUS?
Remote Authentication Dial-In User Service o RADIUS es un protocolo de red que ofrece una gestión centralizada de Autenticación, Autorización y Rendición de Cuentas (AAA - Authentication, Authorization and Accounting ) para los usuarios que se conectan y el servicio de red.  

La autenticación es el proceso de determinar si el cliente (usuario, dispositivo o proceso) es un usuario genuino del sistema. La autorización es el proceso de determinar lo que el cliente está autorizado a hacer en la red. La rendición de cuentas es el proceso de supervisar la actividad del cliente en la red y proporcionar la información necesaria para calcular el coste de los servicios.  

Fue desarrollado originalmente para proporcionar autenticación y autorización para usuarios que acceden a redes mediante líneas telefónicas dial-up, pero su uso se ha expandido a otros tipos de acceso a redes, incluyendo acceso a Internet, redes privadas virtuales (VPN), y redes inalámbricas Wi-Fi.  

RADIUS funciona en un modelo cliente/servidor en el que el cliente RADIUS es generalmente un servidor de acceso a la red, como un servidor VPN, un switch, un router o un punto de acceso inalámbrico, que se conecta al servidor RADIUS para autenticar y autorizar las solicitudes de los usuarios antes de concederles acceso a la red o servicio. El servidor RADIUS contiene o tiene acceso a una base de datos de usuarios con sus credenciales y políticas de acceso.

RADIUS es ampliamente utilizado en empresas, proveedores de servicios de Internet (ISP), y organizaciones para gestionar el acceso a las redes y servicios de forma segura y eficiente. Su capacidad para centralizar la gestión de autenticación y autorización lo hace particularmente útil en entornos con numerosos puntos de acceso y una gran base de usuarios. 

### Instalación LAMP Stack

#### Actualización del Sistema Operativo 

Para empezar, hay que actualizar los paquetes del sistema a la última versión:

``` console
sudo apt update && sudo apt -y upgrade
```

Reiniciar el sistema tras una actualización:

``` console
[ -f /var/run/reboot-required ] && sudo reboot -f
```

#### Instalar Apache Web Server

Instalar el servidor web Apache ejecutando:

``` console
sudo apt -y install apache2
```

Habilita Apache para que se inicie al arrancar:

``` console
sudo systemctl enable --now apache2
```

Incluir el perfil de aplicación de Apache en las normas de UFW:

``` console
sudo ufw allow Apache
```

Compruebe el acceso a Apache visitando la IP o el nombre de host del servidor (`http://ip_address`)

#### Instalar PHP y módulos PHP adicionales

``` console
sudo apt -y install php libapache2-mod-php php-{gd,common,mail,mail-mime,mysql,pear,db,mbstring,xml,curl,zip}
```

Comprobar la versión de PHP:

``` console
php -v
```

#### Instalación de MariaDB

``` console
sudo apt update && sudo apt install mariadb-server
sudo mysql_secure_installation
```

#### Instalación de FreeRADIUS

Instalar FreeRADIUS junto con dos módulos que FreeRADIUS necesitará:
* `freeradius-mysql` - módulo MySQL para FreeRADIUS, para que el servidor pueda hacer contabilidad y autenticación usando MySQL.
* `freeradius-utils` - un módulo que añade características útiles adicionales al servidor FreeRADIUS.

Se puede consultar las versiones de freeradius disponibles en Ubuntu:

``` console
sudo apt policy freeradius
```

Instalar los paquetes FreeRadius desde el repositorio oficial de Ubuntu APT con los siguientes comandos:

``` console
sudo apt -y install freeradius freeradius-mysql freeradius-utils -y
```

#### Comprobar el servidor FreeRADIUS

Se espera que FreeRADIUS funcione bien con la configuración por defecto.  

Para comprobar rápidamente que FreeRADIUS funciona correctamente, lo ejecutaremos en modo debug.  

Detener el servidor FreeRADIUS, ya que se inició automáticamente después de instalarlo.  

``` console
sudo systemctl stop freeradius
```

Arrancar FreeARDIUS en modo debug (recordar usar sudo):

``` console
sudo freeradius -X
```

Detener el modo de debug pulsando Ctrl+C.

Iniciar y habilitar el servicio FreeRADIUS para que se ejecute en el arranque del sistema:

``` console
sudo systemctl enable --now freeradius
```

FreeRADIUS utiliza los puertos UDP 1812 para autenticación y 1813 para accounting. Es necesario asegurarse de que esos puertos están permitidos. El método por el cual se permiten también puede depender de la plataforma que se esté empleando.  

#### Permitir FreeRADIUS en el cortafuegos

Si se utiliza UFW, entonces se pueden abrir ejecutando:  

``` console
sudo ufw allow to any port 1812 proto udp
sudo ufw allow to any port 1813 proto udp
```

#### Configurar RADIUS para utilizar MySQL/MariaDB

Para empezar, acceder a la consola MySQL/MariaDB como root ejecutando el siguiente comando e introduciendo la contraseña en el prompt:

``` console
sudo mysql -u root -p
```

``` sql
CREATE DATABASE radius;
CREATE USER 'radius'@'localhost' IDENTIFIED by 'Somestrongpassword_321';
GRANT ALL PRIVILEGES ON radius.* TO 'radius'@'localhost';
FLUSH PRIVILEGES;
quit;

```

Ahora, para poblar la base de datos con el esquema RADIUS MySQL.

En primer lugar, tendremos que pasar a utilizar el usuario root, de lo contrario, obtenemos acceso denegado al intentar importar, incluso si se usa el comando `sudo`:

``` console
sudo su -
```

Ahora hay que importar el esquema RADIUS MySQL:

``` console
mysql -u root -p radius < /etc/freeradius/3.0/mods-config/sql/main/mysql/schema.sql
```

Cambiemos de nuevo a un usuario no-root ( estamos usando alumno así que usaremos ese usuario):  

``` console
sudo mysql -u root -p -e "use radius;show tables;"
```

Para comprobar las tablas que se acaban de crear en la base de datos radius, basta con ejecutar el siguiente comando e introducir la contraseña de root de MySQL/MariaDB: 

``` console
sudo su - alumno
```
 

``` console
+------------------+
| Tables_in_radius |
+------------------+
| nas              |
| nasreload        |
| radacct          |
| radcheck         |
| radgroupcheck    |
| radgroupreply    |
| radpostauth      |
| radreply         |
| radusergroup     |
+------------------+
```

Crear un enlace blando para el módulo sql en `/etc/freeradius/3.0/mods-enabled/`

``` console
sudo ln -s /etc/freeradius/3.0/mods-available/sql /etc/freeradius/3.0/mods-enabled/
```

A continuación, hay que configurar FreeRADIUS para que utilice SQL. Para ello abrir `/etc/freeradius/3.0/mods-enabled/sql` utilizando su editor de texto favorito, por lo que podemos editar algunos parámetros.  

``` console
sudo nano /etc/freeradius/3.0/mods-enabled/sql
```

A continuación, cambiar el conjunto de derechos de `/etc/freeradius/3.0/mods-enabled/sql`:
``` console
sudo chgrp -h freerad /etc/freeradius/3.0/mods-available/sql
sudo chown -R freerad:freerad /etc/freeradius/3.0/mods-enabled/sql
```

Reiniciar el servicio FreeRADIUS:

``` console
sudo systemctl restart freeradius.service
```

Visualizar logs en caso de error 

``` console
journalctl -xe
```


#### Instalar y configurar daloRADIUS (FreeRADIUS GUI)

daloRADIUS es un popular panel de gestión web RADIUS, que ofrece gestión de usuarios, informes gráficos, contabilidad, un motor de facturación, se integra con GoogleMaps, y mucho más. Es una de las soluciones más populares si necesitas una GUI FreeRADIUS.  

Guía Instalación del Repositorio Oficial  
[https://github.com/lirantal/daloradius/wiki/Installing-daloRADIUS](https://github.com/lirantal/daloradius/wiki/Installing-daloRADIUS)



Cómo probar RADIUS utilizando NTRadPing

* [https://support.secureauth.com/hc/en-us/articles/360019651812-How-To-Test-RADIUS-Using-NTRadPing](https://support.secureauth.com/hc/en-us/articles/360019651812-How-To-Test-RADIUS-Using-NTRadPing)
* [https://community.microfocus.com/img/oes/w/oes_tips/9928/ntradping-1-5-radius-test-utility](https://community.microfocus.com/img/oes/w/oes_tips/9928/ntradping-1-5-radius-test-utility)

🔽 [Enlace Descarga Directa NTRadPing](https://community.microfocus.com/cfs-file/__key/communityserver-wikis-components-files/00-00-00-01-70/ntradping.zip)

### OpenVPN

Para instalar Access Server, utiliza el repositorio oficial. Inicie sesión en su sistema Linux con privilegios de root, e introduzca estos comandos para añadir el repositorio e instalar el paquete 'openvpn-as'. El paquete cliente se instala automáticamente.

Actualizamos los repositorios

``` console
sudo apt update 
```

Instalamos los paquetes que son necesarios `ca-certificates`, `wget`, `net-tools`, `gnupg`

``` console
sudo apt apt -y install ca-certificates wget net-tools gnupg
```
Descargamos los certificados del certificado de OpenVPN

``` console
sudo wget https://as-repository.openvpn.net/as-repo-public.asc -qO /etc/apt/trusted.gpg.d/as-repository.asc
```

Creamos el fichero donde crearemos el repositorio
``` console
sudo touch /etc/apt/sources.list.d/openvpn-as-repo.list
```

Modificamos el fichero para configurar el repositorio de donde descargaremos OpenVpn con las llaves anteriormente descargadas.  
⚠️ Asegurarnos que el repositorio es el de Debian Bookwork, ya que el propio de Ubuntu ha dado bastantes problemas
``` console
echo "deb [arch=amd64 signed-by=/etc/apt/trusted.gpg.d/as-repository.asc] http://as-repository.openvpn.net/as/debian bookworm main" > /etc/apt/sources.list.d/openvpn-as-repo.list
```


Listar repositorios para comprobar que se ha añadido

``` console
inxi -FxrRdupl
```


``` console
sudo apt update && apt -y install openvpn-as
```

### Recursos Radius con OpenVPN

* [https://bytexd.com/freeradius-ubuntu/](https://bytexd.com/freeradius-ubuntu/)
* [https://computingforgeeks.com/how-to-install-freeradius-and-daloradius-on-ubuntu/](https://computingforgeeks.com/how-to-install-freeradius-and-daloradius-on-ubuntu/)
* [https://cloudinfrastructureservices.co.uk/radius-server-linux/](https://cloudinfrastructureservices.co.uk/radius-server-linux/)

sudo /usr/local/openvpn_as/bin/ovpn-init --force
