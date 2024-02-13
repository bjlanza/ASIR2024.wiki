# Triggers

## DELIMITER 

El objetivo del comando `DELIMITER` es mantener abierta la creación de las sentencias que han de componer a los procedimientos para evitar se terminen antes de tiempo.  

Estos delimitadores para nuestras consultas SQL, permiten indicarle a MySQL que todo antes de un delimitador forma parte de un solo bloque de código. Se puede elegir cualquier delimitador.

Cuando se escribe un TRIGGER tenemos una secuencia similar a esta:


```sql

DELIMITER //
CREATE TRIGGER multiplyId BEFORE INSERT ON alumnos
FOR EACH ROW
BEGIN
    SET New.id = (SELECT MAX(id) * 5 FROM alumnos);
END;
//
```

Recuerde volver al delimitador de punto y coma por defecto ; después de crear el disparador.  

Hay que tener en cuenta que la palabra clave DELIMITER es una función propia de la línea de comandos del cliente `mysql` (y algunos otros clientes) y no una característica específica del lenguaje MySQL.  
Así **NO** funcionará si se intenta ejecutarlo mediante una petición a una API a MySQL.  Algunos otros clientes como `PHPMyAdmin` tienen otros métodos para especificar un delimitador no predeterminado.

ℹ️ [Referencia DELIMITER](https://dev.mysql.com/doc/refman/8.0/en/mysql-command-options.html#option_mysql_delimiter)
Un TRIGGER puede ser explícitamente creado sin la necesidad de los DELIMITER de inicio y fin cuando carece de las instrucciones: BEGIN y END lo cual nos indica que la sentencia tiene una estructura simple.  

## Uso de `BEGIN` y `END`

El uso de `BEGIN` y `END` en **MySQL** se aplica para definir un bloque de sentencias en estructuras de control de flujo, como procedimientos almacenados, funciones, y triggers. Este bloque permite agrupar múltiples sentencias SQL que se ejecutarán juntas como parte de una operación. Aquí te explico cómo funcionan:  

* `BEGIN`: Marca el inicio de un bloque de sentencias. Se utiliza para iniciar el agrupamiento de varias sentencias que se desean ejecutar en secuencia.
* `END`: Marca el final de un bloque de sentencias. Cierra el grupo de sentencias iniciado con BEGIN.

Cuando se utiliza un trigger o un procedimiento almacenado, es común que necesites ejecutar múltiples operaciones como respuesta a un evento (en el caso de los triggers) o como parte de una rutina (en los procedimientos almacenados). Los bloques `BEGIN...END` son esenciales para estructurar estas operaciones de manera clara y lógica.  

Por ejemplo, un trigger que actualice dos tablas diferentes después de insertar una fila en una tabla requeriría el uso de BEGIN y END para encerrar las dos sentencias UPDATE:  

```sql
CREATE TRIGGER ejemplo_trigger
AFTER INSERT ON tabla_origen
FOR EACH ROW
BEGIN
    -- Primera operación
    UPDATE tabla_destino1
    SET columna = valor
    WHERE condicion = NEW.condicion;

    -- Segunda operación
    UPDATE tabla_destino2
    SET columna = valor
    WHERE condicion = NEW.condicion;
END;

```

En este ejemplo, las dos operaciones de actualización (`UPDATE`) se ejecutan como parte del trigger después de que se inserta una fila en _tabla_origen_. Los bloques `BEGIN` y `END` aseguran que ambas sentencias se traten como una unidad lógica durante la ejecución del trigger.  

Este mecanismo es especialmente útil para mantener la atomicidad de las operaciones, garantizando que todas las sentencias dentro del bloque se ejecuten como parte de una sola transacción. Esto es crucial en aplicaciones de bases de datos donde la consistencia de los datos es primordial.  

## Ejercicios
### Ejercicio 2

Tenemos la base de datos de un banco que se encarga de gestionar los clientes, las cuentas, los préstamos, los ingresos y todos los movimientos que se producen en el banco.  

**Clientes**

* IdCliente (varchar)
* Nombre (varchar)
* Dirección (varchar)
* Fecha de nacimiento (date)
* Numero_de_cuentas (int)
* Capital (decimal)  

**Cuentas**

* Numero_de_cuenta (varchar)
* IdCliente (varchar)
* Saldo (int)  

**Préstamos**

* IdPrestamo (varchar)
* Numero_de_cuenta (varchar)
* Saldo (decimal)  

**Ingresos**

* IdIngreso (varchar)
* Numero_de_cuenta (varchar)
* Saldo (decimal)

#### Ejercicio 2.3  

Cuando se realiza un préstamo sumar al saldo de la cuenta cliente y al capital del
cliente la cantidad prestada.  

```sql
DELIMITER //
CREATE TRIGGER actualizarCapitalDespuesDePrestamo
AFTER INSERT ON prestamos
FOR EACH ROW
BEGIN
    UPDATE clientes 
    SET capital = capital + NEW.saldo
    WHERE idcliente = (
        SELECT idcliente 
        FROM cuentas
        WHERE numero_de_cuenta = NEW.numero_de_cuenta
    );
END; //
DELIMITER ;

```