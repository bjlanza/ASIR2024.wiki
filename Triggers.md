# Triggers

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
    SET capital = capital + NEW.monto_prestado
    WHERE idcliente = (
        SELECT idcliente 
        FROM cuentas
        WHERE numero_de_cuenta = NEW.numero_de_cuenta
    );
END; //
DELIMITER ;

```