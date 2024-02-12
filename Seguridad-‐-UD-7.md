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

```console
sudo apt install pdsh
``` 
