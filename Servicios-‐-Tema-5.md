# Tema 5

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
cp /etc/postfix/main.cf /etc/postfix/main.cf.orig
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

#### MyDomain y MyHostName
Gestionará el dominio tunombre.net como local

Para que los cambios se realicen, hay que reiniciar PostFix
``` console
sudo /etc/init.d/postfix reload
```

Más información ℹ️  sobre configurar PostFix
> * [https://www.postfix.org/postconf.5.html ](https://www.postfix.org/postconf.5.html)
> * [https://www.postfix.org/STANDARD_CONFIGURATION_README.html](https://www.postfix.org/STANDARD_CONFIGURATION_README.html)
> * [Tutorial Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-postfix-as-a-send-only-smtp-server-on-ubuntu-22-04)
> * [Tutorial Digital Ocean - Configuracion Postfix Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-postfix-on-ubuntu-20-04-es)
