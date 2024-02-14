# UD 7 Alta disponibilidad

## Ejercicio 1

### Enunciado

Ejercicio propuesto 1 (1 punto): Realiza un manual incluyendo capturas de pantalla de los pasos a seguir
para realizar la instalación y configuración de un sistema tolerante a fallos Activo/Activo para una granja de
servidores web utilizando HAPROXY mediante balanceo de carga. Realiza las comprobaciones necesarias
para comprobar que el sistema funciona correctamente.  

Creamos un host y un alias en el DNS para el haproxy

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/47c96b8a-4ee4-4aed-97c9-a232d508a311)

Comprobar que nos resuelva correctamente

```console
sudo nslookup haproxy.bjlanza.salesianas.org
``` 

### Instalación de Haproxy en Linux

```console
sudo apt install haproxy
``` 


## Ejercicio 5

### Enunciado

Realiza un manual incluyendo capturas de pantalla de los pasos a seguir para realizar la instalación y configuración de un clúster Hadoop en modo Multi-Nodo.  
En esta práctica vamos a configurar el sistema Hadoop en modo Multi-Nodo; el cual incluye el sistema de archivos distribuidos de Hadoop (HDFS) y el framework YARN en un esquema también conocido como Multi-Nodo o clúster. 

### Instalación

Instalamos la herramienta `ssh` para acceder a las máquinas de manera segura.

```console
sudo apt install ssh
``` 

Instalacion de `pdsh`

> Pdsh es un cliente shell remoto multihilo que ejecuta comandos en múltiples hosts remotos en paralelo.  Pdsh puede utilizar variosnservicios shell remotos, incluyendo "rsh" estándar, Kerberos IV y ssh.

[Repositorio Github pdsh](https://github.com/chaos/pdsh)  

```console
sudo apt install pdsh
``` 

Editamos el fichero de configuración de Bash

>` ~/.bashrc` y `/etc/bashrc` o `/etc/bash.bashrc`, son archivos [shell script](https://es.wikipedia.org/wiki/Script_de_shell) que nos permiten configurar [Bash](https://es.wikipedia.org/wiki/Bash) cuando se inicia una [Shell](https://es.wikipedia.org/wiki/Shell_(inform%C3%A1tica)) [bash (Bourne-again shell)](https://es.wikipedia.org/wiki/Bash). Configuraciones como puede ser, crear [alias](https://es.wikipedia.org/wiki/Alias_(Unix)) de órdenes, definición de [funciones](https://es.wikipedia.org/wiki/Subrutina), opciones de la [Shell](https://es.wikipedia.org/wiki/Shell_(inform%C3%A1tica)) como la configuración del [prompt](https://es.wikipedia.org/wiki/Prompt), etc.  
> Ambos archivos se cargan cada vez que un usuario ejecuta [Bash](https://es.wikipedia.org/wiki/Bash). Cuando [Bash](https://es.wikipedia.org/wiki/Bash) inicia una [Shell](https://es.wikipedia.org/wiki/Shell_(inform%C3%A1tica)) [bash (Bourne-again shell)](https://es.wikipedia.org/wiki/Bash), la [Shell](https://es.wikipedia.org/wiki/Shell_(inform%C3%A1tica)) primero lee el archivo /etc/bashrc o /etc/bash.bashrc (según que distribución utilicemos) y luego el archivo ~/.bashrc del usuario que ejecuta [Bash](https://es.wikipedia.org/wiki/Bash).  

ℹ️ [Zeppelinux - Descripción y uso de los archivos bashrc y /etc/bashrc/ ](https://www.zeppelinux.es/descripcion-y-uso-de-los-archivos-bashrc-y-etc-bashrc/)  

```console
sudo gedit ~/.bashrc
``` 

Añadimos la siguiente linea a `~/.bashrc` para configurar pdsh con ssh.  

```console
export PDSH_RCMD_TYPE=ssh
``` 

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/4528b07f-c8bd-4f63-a5de-22c7c526d21c)


Generamos un conjunto de claves para ssh. Pulsamos enter para generarlo con las opciones por defecto.

```console
sudo ssh-keygen -t rsa -P ""
``` 

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/0c05d32b-0d99-49a5-bf74-102ff5f462fe)


ℹ️ [Clouding.io - Generación de Claves ssh](https://help.clouding.io/hc/es/articles/4406705095954-Creaci%C3%B3n-de-llaves-con-ssh-keygen)

Exportamos la clave recién generada al fichero `~/ssh/authorized_keys`

Si su cuenta en el sistema remoto aún no contiene un archivo ~/.ssh/authorized_keys, cree uno; en la línea de comandos, introduzca los siguientes comandos:  

```console
mkdir -p ~/.ssh
touch ~/.ssh/authorized_keys
``` 

En el sistema remoto, añadir el contenido de la clave pública (por ejemplo, ~/id_rsa.pub) a una nueva línea del archivo ~/.ssh/authorized_keys; en la consola de comandos, introducir:

```console
sudo cat ~root/.ssh/id_rsa.pub  >> ~/ssh/authorized_keys
``` 

Es recomendable comprobar el contenido de ~/.ssh/authorized_keys para asegurarse de que su clave pública se ha añadido correctamente; en la línea de comandos, introducir:  
 
```console
more ~/.ssh/authorized_keys
``` 

Nos conectamos a localhost para verificar el correcto funcionamiento de localhost

```console
ssh localhost
``` 

![image](https://github.com/bjlanza/ASIR2024/assets/4384524/d957120c-f4a6-4d7a-b354-6bb619a1fedb)


ℹ️ Más Información configuración de claves ssh 
> * [https://www.ibm.com/docs/en/spectrum-archive-ee/1.3.0.0?topic=settings-configuring-key-based-login-openssh](https://www.ibm.com/docs/en/spectrum-archive-ee/1.3.0.0?topic=settings-configuring-key-based-login-openssh)
> * [https://kb.iu.edu/d/aews](https://kb.iu.edu/d/aews)

### Instalación de OpenJDK 8

```console
sudo apt install openjdk-8-jdk
``` 
