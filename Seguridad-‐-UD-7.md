# UD 7 Alta disponibilidad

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
