# Tema 5

⚠️ IMPORTANTE - Los diferentes protocolos de correo utilizan diferentes puertos para transmitir e intercambiar la información, por lo que debemos de asegurarnos que dichos puertos permiten la comunicación, entre los puertos estan 80,443,587,465,143,993.

Si usaramos como firewall en linux ufw, el siguiente comando estable que 

``` console
sudo ufw allow 80,443,587,465,143,993/tcp
```


## Ejercicio 1: Clientes de correo (Mail User Agents - MUAs)

### Mozilla thunderbird en Windows.

### Evolution en Linux.
``` console
sudo apt install evolution
```

### Herramienta Mail (correo) en Windows

## Ejercicio 2: Instalación y configuración de MTA Postfix en Linux.

### Crea un dominio e instala el servicio de envío de correos postfix.

#### Creación Dominio
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/7696053f-e777-434f-ba53-f4471c74767d)

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/be18948d-d4be-4c54-94d1-3c22473a4812)


Comprobamos la resolución del dominio con la herramienta NSlookup en Windows Server y Linux
``` console
nslookup linux.bjlanza.salesianas.org
```

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/32d94d70-9003-4df5-a7eb-1ca5b358d2ae)
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/6312bff9-5c88-4f63-8352-68586d5af946)


#### Configuración PostFix
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/c30dc8b0-dbb1-4687-901d-a6a8590781e9)

Se escoge la opción de sitio de Internet
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/a2e8560b-95b5-40b4-a374-b290f24fd511)

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/a0929eed-e441-4145-93f9-d98c960f3011)

#### Reiniciar Configuración PostFix

Si necesitamos reiniciar la configuración o el menú no ha aparecido ejecutar el comando:  

``` console
sudo dpkg-reconfigure postfix
```

### Crea los usuarios mortadelo, filemon, david y diego.

``` console
sudo adduser mortadelo
```
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/82ccb52a-0223-4b42-8e5d-003b8a261adb)

``` console
sudo adduser filemon
```
``` console
sudo adduser david
```
``` console
sudo adduser diego
```

Si necesitamos cambiar el password de algún usuario
``` console
sudo passwd nombre_usuario
```


Listar usuarios
``` console
sudo cat /etc/passwd | cut -d: -f1
```

``` console
getent passwd {1000..60000}
```
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/b49d10a9-20f5-4681-8509-cb998ab24c24)

Información de un usuario en particular
``` console
getent passwd | grep usuario
```

[Solvetic - Como Ver Lista de Usuarios](https://www.solvetic.com/tutoriales/article/8248-como-ver-lista-de-usuarios-linux/)


![image](https://github.com/bjlanza/ASIR2024/assets/4384524/ef48e5c5-db7f-47c5-8a25-44daee62a4fe)


### Instala el paquete mailutils.

``` console
sudo apt install mailutils
```

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/e0db3ee6-6cd8-4c8d-a84a-d67b9851b2c2)

### Envía un correo desde mortadelo a filemon utilizando la herramienta mailutils.
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/8b6e46aa-1ef3-4a53-b8ec-f6fab8e79eed)

``` console
su filemon
```

``` console
cd /var/mail
```

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/5b4e0f26-c495-4363-a1a0-2bf5e20ff550)


### Sincroniza las cuentas de correo de david y diego en evolution y envía un correo electrónico de david a diego. 

Configura la Identidad del usuario David  
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/31c42d6a-4f5d-4bf8-a33d-0ec0c6690ac9)

En el apartado "Recepción de correo" en el desplegable "Tipo de Servidor" seleccionar la opción "Ninguna"  

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/a24a65e1-a50e-4d5b-a77e-7eeff70dbc3d)

En el apartado "Envío de correo" seleccionar las siguientes opciones:   
* En el apartado **Configuración**, especificar vuestro servidor y como puerto el "**25**" y tener marcado el checkbox "El servidor requiere autenticación".   
* En el apartado **Seguridad**, Método de Cifrado: _STARTTLS después de conectar_.   
* En el apartado **Autenticar**, dentro del desplegable "Tipo" tener la opción seleccionada "Comprobar tipos soportados". 

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/dacecb0e-5440-4a5a-9d1f-68a6faee7569)

Resumen de la configuración de la cuenta.  
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/edc5393a-3806-4755-abbb-f1a1c4082abc)

Realizar los mismos pasos con la cuenta del usuario **diego**.

Enviar un correo desde la cuenta de **david** y comprobar el buzón correo de **diego** en `/var/mail`  

### Verifica que filemon y david tienen correos electrónicos entrantes en su buzón

## Ejercicio 3: Funcionamiento del protocolo SMTP

### Utiliza el cliente telnet como cliente de correo. Para ello desde una máquina de Linux envía
un correo a una cuenta propia utilizando el servicio instalado en la práctica anterior y verifica
que se entrega correctamente.  

Utilizamos la herramienta Telnet para conectarnos al servidor local Postfix, que esta escuchando en el puerto 25

``` console
telnet localhost 25
```
Una vez conectados realizamos los siguientes comandos dentro de Telnet

El comando `HELO` inicia la conversación de la sesión SMTP. El cliente saluda al servidor y se presenta. Por regla general, `HELO` se atribuye con un argumento que especifica el nombre de dominio o la dirección IP del cliente SMTP.  

`EHLO` es una alternativa a `HELO` para los servidores que soportan las extensiones del servicio SMTP (ESMTP). Si el servidor no admite ESMTP, responderá con un error.  

En cualquier caso, `HELO` o `EHLO` es un comando **OBLIGATORIO** para que el cliente SMTP inicie una transferencia de correo.  

``` console
EHLO
```

``` console
MAIL FROM:<correofalso@dominio.com>
```

El comando `RCPT TO` especifica el destinatario. Como argumento, `RCPT TO` incluye un buzón de destino (forward-path).  
En caso de varios destinatarios, RCPT TO se utilizará para especificar cada destinatario por separado.  

``` console
RCPT TO:<vuestro@correo.com> NOTIFY=success,failure
```

Con el comando `DATA`, el cliente pide permiso al servidor para transferir los datos del correo. El código de respuesta `354` concede el permiso, y el cliente inicia la entrega del contenido del correo electrónico línea por línea.  
Esto incluye la fecha, desde la cabecera, el asunto, hasta la cabecera, los adjuntos y el cuerpo del texto.  

``` console
DATA
```

``` console
SUBJECT: Titulo del Correo
```

Escribimos el cuerpo del correo.  
Una última línea que contenga un punto ("` . `") finaliza la transferencia de datos de correo. El servidor responde a la línea final.  


![image](https://github.com/bjlanza/ASIR2024/assets/4384524/2c49bad5-9b03-4e89-91e5-134375bf18ea)  

Más Información sobre el comando `EHLO` en: 
> * [https://mailtrap.io/blog/smtp-commands-and-responses/](https://mailtrap.io/blog/smtp-commands-and-responses/)
> * [https://learn.microsoft.com/en-us/exchange/mail-flow/test-smtp-telnet?view=exchserver-2019](https://learn.microsoft.com/en-us/exchange/mail-flow/test-smtp-telnet?view=exchserver-2019)

### Haz lo mismo con Gmail y Outlook y verifica qué es lo que sucede.



## Ejercicio 4: Configuración del MTA Postfix en Linux (Parte 2).

### Configura el MTA Postfix instalado en Linux para que sea el servidor de correo de la red virtual. 

Para configurar **Postfix** debemos editar su fichero de configuración al igual que otras aplicaciones en Linux.  
Para ello debemos ir a su directorio de configuración. Navegamos a dicho directorio con el comando:  

``` console
cd /etc/postfix
ls 
```
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/0980ca03-6e5c-4860-8ee5-8073ff722ca4)

Más información sobre el directorio `/etc/`
> El directorio /etc/ en Linux alberga archivos de configuración del sistema y de software. Es fundamental para la administración del sistema, ya que contiene scripts de inicio, archivos de configuración de servicios y aplicaciones, y otros archivos esenciales para el funcionamiento del sistema. Los administradores modifican estos archivos para personalizar el comportamiento del sistema y de las aplicaciones.  

El fichero a editar es `main.cf` de Configuración principal. Esta tarea lo podemos realizar con nuestro editor favorito. En este caso usaremos `Gedit` con el comando:

``` console
sudo gedit main.cf
```

⚠️ **RECUERDA** - Antes de editar un fichero de configuración realiza un **BACKUP**

``` console
cp /etc/postfix/main.cf /etc/postfix/main.cf.bk
```

⚠️ **RECUERDA** - Modifica como máximo dos parámetros a la vez y comprueba la sintaxis para verificar que todo esta correcto. Esto lo puedes hacer con el siguiente comando.

``` console
postfix check
(salida vacía - significa que la sintaxis es correcta)
```

Editamos el fichero main.cf para que cumpla con los requisitos especificados.  

#### Saludo (Banner)

Saludará a los clientes con el mensaje: "_xubuntu.tunombre.net ESMTP Postfix (Ubuntu)_". (En tu
nombre pon tu nombre y primer apellido).  

El parámetro smtpd_banner de Postfix establece el texto del banner de bienvenida SMTP de un servidor. El valor por defecto es:

``` console
smtpd_banner = $myhostname ESMTP $mail_name
```

Lo configuramos según lo especificado

``` console
smtpd_banner = linux.bjlanza.salesianas.org ESMTP Postfix (Ubuntu)
```

#### MyHostName y MyDomain
Gestionará el dominio tunombre.net como local

``` console
myhostname = linux.bjlanza.salesianas.org
mydomain = bjlanza.salesianas.org
```

#### Reenvío dentro de las Redes permitidas (Mynetworks)
Solo permitirá el reenvío de correos enviados desde la red 180.180.X.0/24 y desde el equipo local  

ℹ️ Recuerda que el rango **X** del tercer octeto de la red 180.180.X.0/24, corresponde a tu número dentro de la lista de clase.

``` console
mynetworks = 180.180.23.0/24 127.0.0.0/8 [::ffff:127.0.0.0]/124 [::1]/128
```

El Parámetro mynetworks es la lista de clientes SMTP remotos "de confianza" que tienen más privilegios que los "extraños". En particular, a los clientes SMTP "de confianza" se les permite retransmitir correo a través de Postfix. Ver la descripción del parámetro smtpd_relay_restrictions en el manual [postconf(5)](https://www.postfix.org/postconf.5.html). 

Se puede especificar la lista de direcciones de red "de confianza" a mano o se puede dejar que Postfix lo haga por el usuario (que es el valor por defecto). Ver la descripción del parámetro mynetworks_style para más información.  

Si se especifica la lista mynetworks a mano, Postfix ignora el parámetro mynetworks_style.  

Especificar una lista de direcciones de red o patrones de red/máscara de red, separados por comas y/o espacios en blanco. Las líneas largas pueden continuarse comenzando la siguiente línea con un espacio en blanco.  

La máscara de red especifica el número de bits de la parte de red de una dirección de host. También puede especificar patrones "/archivo/nombre" o "tipo:tabla". Un patrón "/archivo/nombre" se sustituye por su contenido; una tabla de búsqueda "tipo:tabla" se busca cuando una entrada de la tabla coincide con una cadena de búsqueda (el resultado de la búsqueda se ignora).  

#### home_mailbox  

Los buzones de los usuarios se almacenan en formato maildir en el directorio Maildir dentro del home de cada usuario (por ejemplo /home/mortadelo/Maildir).  

Este requisito se realiza con el parámetro `home_mailbox`, siendo el  Nombre de ruta opcional de un archivo de buzón relativo al directorio principal de un usuario local. Especifique una ruta que termine en "/" para la entrega al estilo qmail.  

``` console
home_mailbox = Maildir/
```

#### Tamaño máximo directorio de correo 1 GBytes  

``` console
mailbox_size_limit = 1000000000
```

#### El tamaño máximo de los mensajes de correo será de 5 MBytes

``` console
message_size_limit = 1000000000
```

#### Reiniciar PostFix
Para que los cambios se realicen, hay que reiniciar PostFix  

``` console
sudo service postfix restart
```
o

``` console
sudo /etc/init.d/postfix reload
```

o

``` console
sudo systemctl restart postfix
```

> Los comandos systemctl y service en Linux son herramientas para gestionar servicios (o demonios) en el sistema, pero difieren en varios aspectos debido a las diferencias entre los sistemas de inicio que utilizan, SystemD y System V init respectivamente.  

> **systemctl**
> `systemctl` es parte de SystemD, el sistema de inicio y gestión de servicios adoptado por muchas distribuciones Linux modernas como Ubuntu (a partir de 15.04), `CentOS` (a partir de la versión 7), `Fedora`, y `Debian` (a partir de la versión 8).  
> * Ofrece funcionalidades avanzadas para manejar el sistema y los servicios, como habilitar/deshabilitar servicios para que se inicien en el arranque, revisar el estado de los servicios, iniciar/detener/reiniciar servicios, y más.
> * Permite manejar no solo servicios, sino también unidades SystemD, que incluyen montajes, dispositivos, y sockets, entre otros.  
> Ejemplo de uso: `systemctl start servicio, systemctl enable servicio, systemctl status servicio.`  
> service
>*  El comando service es una herramienta más antigua asociada con System V init, el sistema de inicio utilizado por versiones anteriores de distribuciones Linux.
> * Proporciona una forma simple de iniciar, detener, reiniciar y ver el estado de los servicios en el sistema. Es más limitado en funcionalidades comparado con systemctl.
> * En sistemas que utilizan SystemD, el comando service actúa como un wrapper o envoltorio que redirige los comandos al sistema SystemD, por lo que aún se puede utilizar para gestionar servicios de manera compatible hacia atrás.
> Ejemplo de uso: `service servicio start, service servicio status.`
> Resumen
> La principal diferencia entre `systemctl` y `service` radica en el sistema de gestión de servicios que utilizan. systemctl es parte del sistema SystemD, ofreciendo un control más granular y opciones avanzadas para gestionar todos los aspectos del sistema, mientras que service es más antiguo y está diseñado para trabajar con el sistema de inicio System V init. Aunque ambos pueden usarse para controlar servicios en sistemas modernos que usan SystemD, systemctl proporciona una interfaz más coherente y potente acorde a las funcionalidades que SystemD soporta.

#### Conexiones SMTP  

Permitirá conexiones SMTP y conexiones SMTPS en el puerto 25 usando STARTTLS (usará un certificado digital autofirmado)  

#### Sincronización de Cuentas de correo  

Sincroniza las cuentas de correo de david y diego en evolution y envía un correo electrónico de david a diego.  

#### Verificar directorio Maildir

Verifica que david tienen correos electrónicos entrantes en su buzón en su directorio Maildir, pero que no puede visualizarlos a través de evolution.  

No pueden visualizar los correos entrantes en “Evolution”, solo pueden en “Maildir”  


### Depurar PostFix

[https://www.postfix.org/DEBUG_README.html](https://www.postfix.org/DEBUG_README.html)


Deberían estar en `/var/log/mail.log`. Sin embargo, parece que usted (o su proveedor) ha cambiado la configuración de su instalación syslog. Usar el syslogd simple en lugar de rsyslogd es muy posible, pero entonces puede esperar que las cosas funcionen diferente a sus expectativas.


Más información ℹ️  sobre configurar PostFix
> * [https://www.postfix.org/postconf.5.html ](https://www.postfix.org/postconf.5.html)
> * [https://www.postfix.org/STANDARD_CONFIGURATION_README.html](https://www.postfix.org/STANDARD_CONFIGURATION_README.html)
> * [Tutorial Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-postfix-as-a-send-only-smtp-server-on-ubuntu-22-04)
> * [Tutorial Digital Ocean - Configuracion Postfix Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-postfix-on-ubuntu-20-04-es)


## Ejercicio 5: Instalación y configuración del servidor Dovecot POP/IMAP en Linux.

### Instalación de Dovecot

[Dovecot Página oficial](https://www.dovecot.org/)  

``` console
sudo apt update && sudo apt install dovecot-core dovecot-pop3d dovecot-imapd
```
Esto instalará los componentes principales de Dovecot, junto con los protocolos IMAP y POP3. El paquete dovecot-core proporciona el núcleo del servidor Dovecot, mientras que los paquetes dovecot-imapd y dovecot-pop3d proporcionan soporte para los protocolos IMAP y POP3, respectivamente.  

Existen otros módulos de Dovecot, como dovecot-sieve (filtrado de correo), dovecot-solr (búsqueda de texto completo), dovecot-antispam (formación de filtros antispam) y dovecot-ldap (directorio de usuarios).  

También se pueden instalar varios módulos de Dovecot como soporte de bases de datos MySQL y PostgreSQL, filtrado de correo, búsqueda de texto completo, formación de filtros de spam y directorio LDAP. Para instalar módulos adicionales ejecutar el siguiente comando (⚠️ No necesario para este ejercicio):


``` console
sudo apt install dovecot-sieve dovecot-solr dovecot-antispam 
```

### Configuración de Dovecot  

#### Protocolos SSl en Dovecot  

Abrimos el directorio `/usr/share/dovecot` 
``` console
cd /usr/share/dovecot
ls
```
Contenidos del directorio `/usr/share/dovecot` 
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/bb5b2f92-1da6-4a44-9737-278e37b58f42)

Editamos el fichero `dovecot-openssl.cnf` con nuestro programa favorito en este caso `gedit`

``` console
sudo gedit dovecot-openssl.cnf
```

Cambiamos la línea de `commonName = @commonName@` por nuestro dominio

``` console
commonName = linux.bjlanza.salesianas.org
```

Creamos el directorio `/etc/dovecot/ssl` 

``` console
sudo mkdir /etc/dovecot/ssl
```

Dentro del directorio `/usr/share/dovecot` ejecutamos el script `mkcert.sh`

``` console
sudo ./mkcert.sh
```

Captura de pantalla al ejecutar `sudo ./mkcert.sh`
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/72f1e73f-6bac-4c64-9588-a190bbd4eb88)


ℹ️ [Dovecot - Manual dovecot_ssl_configuration](https://doc.dovecot.org/configuration_manual/dovecot_ssl_configuration/)


### Configurar Dovecot

Todos los archivos de configuración de Dovecot están presentes en el directorio `/etc/dovecot/`. En este directorio hay varios archivos. Cada archivo se refiere a un conjunto específico de parámetros incluidos por el archivo principal, una vez que se inicia el servicio.  

Nos situamos en el directorio de configuración `/etc/dovecot/conf.d`
``` console
cd /etc/dovecot/conf.d
ls
```

⚠️ RECUERDA antes de modificar un archivo de configuración realiza un BACKUP por ejemplo

`sudo cp /etc/dovecot/dovecot.conf /etc/dovecot/dovecot.conf.bak `

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/7cbc7d88-c136-47b8-9226-c9fc271a4049)

Configurar el servidor Dovecot POP/IMAP en Linux con las siguientes configuraciones.

#### Acceso al buzón por usuarios de la red virtual
Permitirá a los usuarios de la red virtual acceder a sus buzones de correo. Para ello hay que
configurar el parámetro mail_location en el fichero `/etc/dovecot/conf.d/10-mail.conf` para que recoja
los correos de la ruta maildir del home de cada usuario (tal y como se configuró el servidor smtp).  

Modificamos el archivo `10-mail.conf` con nuestro editor favorito
``` console
sudo gedit 10-mail.conf
```

Comentamos con un # la línea 30 del parámetro `mail_location`

``` console
# mail_location = mbox:~/mail:INBOX=/var/mail/%u
```

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/ef064806-8329-42e1-9f90-070c79fc4138)

Descomentar la línea 24 del parámetro `mail_location`

``` console
mail_location = maildir:~/Maildir
```

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/d7386323-b3f1-450a-859c-44f6979e7e6f)

⚠️ No olvides de salvar el archivo modificado.  

#### Solo se permitirán conexiones seguras.

Para proteger las comunicaciones por correo electrónico, se debe activar el cifrado SSL/TLS. Para ello, es necesario editar el archivo `/etc/dovecot/conf.d/10-ssl.conf`

``` console
sudo gedit 10-ssl.conf
```

Comprobar que existen los siguientes archivos:  
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/0814aee9-85be-41c3-b810-65e3edd7ccb3)

``` console
ssl_cert = </etc/dovecot/private/dovecot.pem
ssl_key = </etc/dovecot/private/dovecot.key
```

Verificamos el contenido de cada uno de los archivos

``` console
sudo cat /etc/dovecot/private/dovecot.pem
sudo cat /etc/dovecot/private/dovecot.key
```

Contenido del certificado `/etc/dovecot/private/dovecot.pem`
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/df47acf0-2fb4-420c-a735-3447ec6f8296)

#### Los métodos de autenticación permitidos serán PLAIN y LOGIN

Modificamos el fichero `10-auth.conf`

``` console
sudo gedit 10-auth.conf
```

Modificamos la línea 10, descomentandola y modificando el yes por un no
``` console
disable_plaintext_auth = no
```

Resultado de la edición del fichero `10-auth.conf`. Podemos dejar la línea anterior comentada o borrarla.
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/e3fe11da-8784-4cec-8dc5-8d1b87c622f1)


### Iniciar y habilitar Dovecot

Una vez que haya terminado de configurar Dovecot, puede iniciar el servicio Dovecot utilizando el siguiente comando: 

``` console
sudo systemctl start dovecot
```

Para asegurarse de que Dovecot se inicia automáticamente al arrancar, ejecutar el siguiente comando:  

``` console
sudo systemctl enable dovecot 
```
Esto permitirá que Dovecot se inicie automáticamente cada vez que arranque el sistema.  


### Reiniciar el demonio de Dovecot

Una vez que haya configurado Dovecot, reinicie su demonio para probar su configuración utilizando el siguiente comando:

``` console
sudo service dovecot restart
```

### Comprobar el estado de PostFix y Dovecot

Tras asegurarnos de haber reiniciado los servicios de PostFix y DoveCot.  
Comprobamos su estado.

``` console
sudo service postfix status
```

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/130c6475-c2c2-4dba-ae0e-ccea170ea813)

``` console
sudo service dovecot status
```

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/8cfa74fb-b067-4ce4-93b5-3313e8552106)

### Configura tu servidor DNS para que resuelva imap.tunombre.net.

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/e594d939-880c-4f1e-a2e0-51ad3dc6d18d)


### Sincroniza las cuentas de correo de david y diego en evolution y envía un correo electrónico de david a
diego.

### Verifica que david tienen correos electrónicos entrantes en su buzón en su directorio Maildir, y que también
puede visualizarlos a través de Evolution.

### Más información ℹ️  sobre configurar Dovecot
> * [https://ubuntu.com/server/docs/mail-dovecot](https://ubuntu.com/server/docs/mail-dovecot)
> * [https://tecadmin.net/install-dovecot-ubuntu-20-04/](https://tecadmin.net/install-dovecot-ubuntu-20-04/)

## Ejercicio 6: Cliente webmail Roundcube en Linux.

### Configuracion DNS Webmail
En el servidor Windows 2022, configuramos una dirección dns para el webmail.
 
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/d7162677-1ea8-4dfe-a1b3-5bfbd0fab953)

Comprobamos que desde el linux resuelve correctamente dicha dirección con la herramienta NSlookup

``` console
sudo nslookup webmail.bjlanza.salesianas.org
```

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/6e431522-5906-44e3-b55c-3c08cb2b1af0)

⚠️ RECUERDA la IP que tiene que aparecer en tu ejemplo es la del Rango `180.180.X.Y`. Donde X es tú número de alumno en la lista alfabética.

### Instalación Webmail Roundcube
Instala y configura el cliente webmail Roundcube en Linux para qué permita a los usuarios
enviar correo usando el servidor Postfix configurado en el ejercicio 4; y acceder a sus buzones
usando el servidor Dovecot IMAP configurado en el ejercicio 5.

#### Instalación del SGBD MariaDB

``` console
sudo apt update
sudo apt install mariadb-server
```

ℹ️ MariaDB es la versión opensource de MySQL

Para comprobar la correcta instalación de MariaDB podemos realizar el comando:  

``` console
sudo mariadb --version
```

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/0337ab62-5905-4e53-807f-6b9dba739ffa)

Si se acaba de instalar MariaDB, se debe ejecutar este comando para establecer una contraseña para el usuario root y securizar la instalación.

``` console
sudo mysql_secure_installation
```
Además de solicitar una nueva contraseña de root, esta utilidad permite eliminar el usuario anónimo (creado por defecto, para pruebas), deshabilitar el acceso remoto del usuario root (root sólo puede conectarse desde 'localhost'), eliminar la base de datos de prueba y los privilegios mediante la recarga de la tabla de privilegios. Todo ello con sólo pulsar la tecla Intro un par de veces 🙂 ¡No está mal!

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/aa186d80-4730-46d7-b18d-b4e264be6880)


#### Creación de la DB para Roundcube

Conectamos con el SGBD de MariaDB

``` console
mysql -u root -p
```

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/fd1af0eb-609d-45d7-a497-8c984698e352)

💻 RECUERDA ahora estamos dentro de la línea de comandos CLI de MariaDB

Creamos la base de datos para Roundcube

``` sql
CREATE DATABASE roundcubedb DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
```

Resultado de la sentencia SQL de creación de la base de datos
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/0a29aca6-65bc-4d88-a077-056d5ecf9863)

Podemos consultar las bases de datos con la sentencia: 

``` sql
SHOW DATABASES;
```
Resultado de mostrar las bases de datos
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/a8c1a73a-83a7-476a-b117-94706b9cddfe)

Crear un usuario en la base de datos

``` sql
CREATE USER 'dbuser'@'localhost' IDENTIFIED BY 'alumno';
```

Resultado de la sentencia de creación del usuario
![image](https://github.com/bjlanza/ASIR2024/assets/4384524/6018a6b1-7301-4de0-8aea-5366fb5c5b0d)

``` sql
GRANT ALL PRIVILEGES ON roundcubedb.* TO 'dbuser'@'localhost';
```

Resultado de la sentencia de modificar los privilegios 

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/a47f4dc1-9517-43b7-a9e0-fe50c530b95b)

Refrescar Privilegios

La sentencia FLUSH PRIVILEGES en MySQL se utiliza para recargar los privilegios del servidor desde las tablas de privilegios. Esto es necesario después de realizar cambios directos en las tablas de privilegios, MySQL vuelve a leer la información de privilegios, asegurando que los cambios sean efectivos inmediatamente sin necesidad de reiniciar el servidor.  

``` sql
FLUSH PRIVILEGES;
```

Salimos de la CLI de MariaDB con:

``` sql
exit
```

#### Instalación Apache

ℹ️ Siempre antes de instalar algún paquete es recomendable actualizar el gestor de paquetes

``` console
sudo apt update
```

Instalamos Apache2 como webserver

``` console
sudo apt install apache2
```

Comprobamos la correcta instalación con:

``` console
apache2 -v
```

``` console
alumno@ASIR2:/etc/apache2/sites-available$ apache2 -v
Server version: Apache/2.4.55 (Ubuntu)
Server built:   2023-10-26T13:37:01
```

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/52262154-0b72-49ea-b58a-0713fd827424)

Podemos comprobar el estado del servicio de Apache  
``` console
alumno@ASIR2:/etc/apache2/sites-available$ sudo systemctl status apache2
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: active (running) since Sun 2024-02-04 20:09:48 CET; 1h 18min ago
       Docs: https://httpd.apache.org/docs/2.4/
    Process: 11720 ExecStart=/usr/sbin/apachectl start (code=exited, status=0/SUCCESS)
   Main PID: 11725 (apache2)
      Tasks: 6 (limit: 4601)
     Memory: 10.0M
        CPU: 342ms
     CGroup: /system.slice/apache2.service
             ├─11725 /usr/sbin/apache2 -k start
             ├─11727 /usr/sbin/apache2 -k start
             ├─11728 /usr/sbin/apache2 -k start
             ├─11731 /usr/sbin/apache2 -k start
             ├─11732 /usr/sbin/apache2 -k start
             └─11733 /usr/sbin/apache2 -k start

feb 04 20:09:48 ASIR2 systemd[1]: Starting apache2.service - The Apache HTTP Server...
feb 04 20:09:48 ASIR2 apachectl[11724]: AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using>
feb 04 20:09:48 ASIR2 systemd[1]: Started apache2.service - The Apache HTTP Server.

```

#### Instalación PHP 8.1

``` console
sudo apt install php 
```

``` console
php -v
```

Instalación de extensiones de PHP

``` console
sudo apt install php8.1-gd php8.1-common php8.1-phpdbg php-imagick php8.1-imap php8.1-xml php8.1-opcache php8.1-mbstring php8.1-curl php8.1-zip php8.1-bz2 php8.1-intl php-mysql -y 
```

Otro ejemplo sería juntando paquetes de la serie 8.1

Podemos ver las extensiones al pulsar la tecla Tabulador al tener escrito casi todo el comando

``` console
sudo apt install php8.1-
```

``` console
alumno@ASIR2:/etc/apache2/sites-available$ sudo apt install php8.1
php8.1                 php8.1-gd              php8.1-mbstring        php8.1-psr             php8.1-uopz
php8.1-amqp            php8.1-gearman         php8.1-mcrypt          php8.1-raphf           php8.1-uploadprogress
php8.1-apcu            php8.1-gmagick         php8.1-memcache        php8.1-readline        php8.1-uuid
php8.1-ast             php8.1-gmp             php8.1-memcached       php8.1-redis           php8.1-xdebug
php8.1-bcmath          php8.1-gnupg           php8.1-mongodb         php8.1-rrd             php8.1-xml
php8.1-bz2             php8.1-http            php8.1-msgpack         php8.1-smbclient       php8.1-xmlrpc
php8.1-cgi             php8.1-igbinary        php8.1-mysql           php8.1-snmp            php8.1-xsl
php8.1-cli             php8.1-imagick         php8.1-oauth           php8.1-soap            php8.1-yac
php8.1-common          php8.1-imap            php8.1-odbc            php8.1-solr            php8.1-yaml
php8.1-curl            php8.1-interbase       php8.1-opcache         php8.1-sqlite3         php8.1-zip
php8.1-dba             php8.1-intl            php8.1-pcov            php8.1-ssh2            php8.1-zmq
php8.1-dev             php8.1-ldap            php8.1-pgsql           php8.1-stomp           
php8.1-ds              php8.1-libvirt-php     php8.1-phpdbg          php8.1-sybase          
php8.1-enchant         php8.1-mailparse       php8.1-ps              php8.1-tideways        
php8.1-fpm             php8.1-maxminddb       php8.1-pspell          php8.1-tidy 
```

``` console
sudo apt install php8.1-{common,phpdbg,imap,xml,opcache,mbstring,curl,zip,bz2,intl,mysql}
```

Comprobar los módulos instalados con:

``` console
php --modules
```

#### Crear Host Virtual para Webmail

En caso de utilizar el servidor web Apache, hay que crear un host virtual para Roundcube.  

``` console
cd /etc/apache2/sites-available
```

Crear el fichero para el Host Virtual

``` console
sudo gedit webmail.conf
```

Eliminar el contenido anterior y configurarlo para nuestro webmail.

``` xml
<VirtualHost *:80>
  ServerName webmail.bjlanza.salesianas.org
  DocumentRoot /var/www/roundcube/

  ErrorLog ${APACHE_LOG_DIR}/roundcube_error.log
  CustomLog ${APACHE_LOG_DIR}/roundcube_access.log combined

  <Directory />
    Options FollowSymLinks
    AllowOverride All
  </Directory>

  <Directory /var/www/roundcube/>
    Options FollowSymLinks MultiViews
    AllowOverride All
    Order allow,deny
    allow from all
  </Directory>

</VirtualHost>
```

Habilitar el Virtual Host

``` console
sudo a2ensite webmail.conf
```

``` console
alumno@ASIR2:/etc/apache2/sites-available$ sudo a2ensite webmail.conf
Enabling site webmail.
To activate the new configuration, you need to run:
  systemctl reload apache2
```

> `A2ensite` es un script de Debian/Ubuntu que habilita un sitio web especificado (que contiene un bloque **VirtualHost**) dentro de la configuración de **apache2**. Mediante la creación de enlaces simbólicos en `/etc/apache2/sites-enabled`. Este comando simplifica el proceso de activación de sitios web en el servidor, facilitando su gestión sin necesidad de manipular directamente los archivos de configuración.

Reiniciar Apache

``` console
sudo systemctl reload apache2
sudo service apache2 restart
```

#### Instalación Roundcube

[https://roundcube.net/download/](https://roundcube.net/download/)

Descargamos la última version de Roundcube

``` console
wget https://github.com/roundcube/roundcubemail/releases/download/1.6.6/roundcubemail-1.6.6-complete.tar.gz
```

Salida del terminal del comando wget

``` console
alumno@ASIR2:~/Descargas$ wget https://github.com/roundcube/roundcubemail/releases/download/1.6.6/roundcubemail-1.6.6-complete.tar.gz
--2024-02-04 21:42:03--  https://github.com/roundcube/roundcubemail/releases/download/1.6.6/roundcubemail-1.6.6-complete.tar.gz
Resolviendo github.com (github.com)... 140.82.121.3
Conectando con github.com (github.com)[140.82.121.3]:443... conectado.
Petición HTTP enviada, esperando respuesta... 302 Found
Ubicación: https://objects.githubusercontent.com/github-production-release-asset-2e65be/4224042/0b881dde-b05c-4ebf-96c7-a05b7d7b825b?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240204%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240204T204202Z&X-Amz-Expires=300&X-Amz-Signature=4ffe52207ac997572bbe9c5cd303b2e111e41ed2b377a950ae1c588ae6eacb0d&X-Amz-SignedHeaders=host&actor_id=0&key_id=0&repo_id=4224042&response-content-disposition=attachment%3B%20filename%3Droundcubemail-1.6.6-complete.tar.gz&response-content-type=application%2Foctet-stream [siguiente]
--2024-02-04 21:42:04--  https://objects.githubusercontent.com/github-production-release-asset-2e65be/4224042/0b881dde-b05c-4ebf-96c7-a05b7d7b825b?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240204%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240204T204202Z&X-Amz-Expires=300&X-Amz-Signature=4ffe52207ac997572bbe9c5cd303b2e111e41ed2b377a950ae1c588ae6eacb0d&X-Amz-SignedHeaders=host&actor_id=0&key_id=0&repo_id=4224042&response-content-disposition=attachment%3B%20filename%3Droundcubemail-1.6.6-complete.tar.gz&response-content-type=application%2Foctet-stream
Resolviendo objects.githubusercontent.com (objects.githubusercontent.com)... 185.199.110.133, 185.199.109.133, 185.199.111.133, ...
Conectando con objects.githubusercontent.com (objects.githubusercontent.com)[185.199.110.133]:443... conectado.
Petición HTTP enviada, esperando respuesta... 200 OK
Longitud: 5895753 (5,6M) [application/octet-stream]
Guardando como: ‘roundcubemail-1.6.6-complete.tar.gz’

roundcubemail-1.6.6-complete.tar. 100%[============================================================>]   5,62M  --.-KB/s    en 0,1s    

2024-02-04 21:42:05 (42,3 MB/s) - ‘roundcubemail-1.6.6-complete.tar.gz’ guardado [5895753/5895753]
``` 

Descomprimir y mover la carpeta descomprimida

``` console
tar xvf roundcubemail-1.6.6-complete.tar.gz

sudo mkdir -p /var/www/

sudo mv roundcubemail-1.6.6 /var/www/roundcube
```

Entra en el directorio roundcube

``` console
cd /var/www/roundcube
```

Establecer el usuario del servidor web (`www-data`) como propietario de los directorios `temp` y `logs` para que el servidor web pueda escribir en estos dos directorios.

``` console
sudo chown www-data:www-data temp/ logs/ -R
```

Cargar la Base de datos

``` console
sudo mysql roundcubedb < /var/www/roundcube/SQL/mysql.initial.sql
```

#### Inicializar Instalador Web

Ahora se puede acceder a http://webmail.dominio.com/installer/ en el navegador para iniciar el asistente de instalación de Roundcube.  

La primera página comprobará si se cumplen todos los requisitos del servidor. Si faltan algunas dependencias, es necesario instalarlas en el servidor y luego actualizar la página de nuevo. Una vez que todo esté configurado correctamente, basta con hacer clic en "SIGUIENTE" en la parte inferior de la página para continuar con el siguiente paso.  

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/15b204d9-473c-4487-b06f-c2c3e8996e1c)

Configuración de los parámetros de la base de datos

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/a5293347-ffc3-45ab-9f74-addb467fbaed)

Configuración de los parámetros de IMAP

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/4bf20d36-4657-4348-b88e-a2afd1679a2a)

Configuración de los parámetros de SMTP

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/75e4700b-e7e2-4175-8262-8ef1211acf8d)


Al final de la página podremos dar al botón de crear fichero de configuración

Una vez descargado el fichero `config.inc.php` lo movemos a `/var/www/roundcube/config/`
``` console
alumno@ASIR2:~/Descargas$ ls
config.inc.php  roundcubemail-1.6.6-complete.tar.gz
alumno@ASIR2:~/Descargas$ mv config.inc.php /var/www/roundcube/config/
```

Último paso del configurador

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/ee9b087b-c8b0-4819-9aba-c9b3a4181f7b)


#### ℹ️ [LinuxBabe Tutorial Completo](https://www.linuxbabe.com/mail-server/install-roundcube-webmail-debian-apache-nginx)

### Acceder a Roundcube con el usuario Diego

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/b3ee7f60-8812-4b20-83f8-aa10d4fbbbff)


Accede a Roundcube con el usuario diego y verifica que puede ver los correos entrantes.