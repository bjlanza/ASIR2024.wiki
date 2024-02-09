# Práctica UD3

## Ejercicio 1

### Crea una base de datos que contenga al menos 8 tablas relacionadas entre sí.

#### Esquema

Equipos  
* id_equipo (PK)
* nombre
* ciudad
* año_fundacion
* presidente

Jugadores  
* id_jugador (PK)
* nombre
* fecha_nacimiento
* nacionalidad
* id_equipo (FK a Equipos)
* posicion
* numero_camiseta

Partidos  
* id_partido (PK)
* fecha
* lugar
* id_equipo_local (FK a Equipos)
* id_equipo_visitante (FK a Equipos)
* goles_local
* goles_visitante

Goles
* id_gol (PK)
* id_partido (FK a Partidos)
* id_jugador (FK a Jugadores)
* minuto
* tipo_gol (penalti, juego abierto, falta directa)

Tarjetas  
* id_tarjeta (PK)
* id_partido (FK a Partidos)
* id_jugador (FK a Jugadores)
* minuto
* tipo (amarilla, roja)

Cambios  
* id_cambio (PK)
* id_partido (FK a Partidos)
* id_jugador_sale (FK a Jugadores)
* id_jugador_entra (FK a Jugadores)
* minuto

Entrenadores  
* id_entrenador (PK)
* nombre
* nacionalidad
* fecha_nacimiento

Contratos
* id_contrato (PK)
* id_jugador (FK a Jugadores)
* id_equipo (FK a Equipos)
* id_entrenador (FK a Entrenadores)
* fecha_inicio
* fecha_fin
* salario

### Esquema Conceptual de la Base de Datos de Fútbol

Equipos

* Relacionado con Jugadores mediante id_equipo.
* Relacionado con Partidos como id_equipo_local y id_equipo_visitante.
* Relacionado con Contratos mediante id_equipo.

Jugadores

* Relacionado con Goles mediante id_jugador.
* Relacionado con Tarjetas mediante id_jugador.
* Relacionado con Cambios como id_jugador_sale y id_jugador_entra.
* Relacionado con Contratos mediante id_jugador.

Partidos

* Relacionado con Goles mediante id_partido.
* Relacionado con Tarjetas mediante id_partido.
* Relacionado con Cambios mediante id_partido.

Goles, Tarjetas, Cambios

Estas tablas se relacionan con Jugadores y Partidos como se ha descrito anteriormente.

Entrenadores

* Relacionado con Contratos mediante id_entrenador.

Contratos

Esta tabla intermedia establece relaciones entre Jugadores, Equipos, y Entrenadores.

### SQL

``` sql
-- Creación de la base de datos
CREATE DATABASE IF NOT EXISTS FutbolDB;
USE FutbolDB;

-- Creación de la tabla Equipos
CREATE TABLE IF NOT EXISTS Equipos (
    id_equipo INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(255) NOT NULL,
    ciudad VARCHAR(255) NOT NULL,
    año_fundacion YEAR NOT NULL,
    presidente VARCHAR(255) NOT NULL
);

-- Creación de la tabla Jugadores
CREATE TABLE IF NOT EXISTS Jugadores (
    id_jugador INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(255) NOT NULL,
    fecha_nacimiento DATE NOT NULL,
    nacionalidad VARCHAR(255) NOT NULL,
    id_equipo INT,
    posicion VARCHAR(255) NOT NULL,
    numero_camiseta INT NOT NULL,
    FOREIGN KEY (id_equipo) REFERENCES Equipos(id_equipo) ON DELETE SET NULL
);

-- Creación de la tabla Partidos
CREATE TABLE IF NOT EXISTS Partidos (
    id_partido INT AUTO_INCREMENT PRIMARY KEY,
    fecha DATE NOT NULL,
    lugar VARCHAR(255) NOT NULL,
    id_equipo_local INT,
    id_equipo_visitante INT,
    goles_local INT DEFAULT 0,
    goles_visitante INT DEFAULT 0,
    FOREIGN KEY (id_equipo_local) REFERENCES Equipos(id_equipo) ON DELETE SET NULL,
    FOREIGN KEY (id_equipo_visitante) REFERENCES Equipos(id_equipo) ON DELETE SET NULL
);

-- Creación de la tabla Goles
CREATE TABLE IF NOT EXISTS Goles (
    id_gol INT AUTO_INCREMENT PRIMARY KEY,
    id_partido INT,
    id_jugador INT,
    minuto INT NOT NULL,
    tipo_gol ENUM('penalti', 'juego abierto', 'falta directa') NOT NULL,
    FOREIGN KEY (id_partido) REFERENCES Partidos(id_partido) ON DELETE CASCADE,
    FOREIGN KEY (id_jugador) REFERENCES Jugadores(id_jugador) ON DELETE SET NULL
);

-- Creación de la tabla Tarjetas
CREATE TABLE IF NOT EXISTS Tarjetas (
    id_tarjeta INT AUTO_INCREMENT PRIMARY KEY,
    id_partido INT,
    id_jugador INT,
    minuto INT NOT NULL,
    tipo ENUM('amarilla', 'roja') NOT NULL,
    FOREIGN KEY (id_partido) REFERENCES Partidos(id_partido) ON DELETE CASCADE,
    FOREIGN KEY (id_jugador) REFERENCES Jugadores(id_jugador) ON DELETE SET NULL
);

-- Creación de la tabla Cambios
CREATE TABLE IF NOT EXISTS Cambios (
    id_cambio INT AUTO_INCREMENT PRIMARY KEY,
    id_partido INT,
    id_jugador_sale INT,
    id_jugador_entra INT,
    minuto INT NOT NULL,
    FOREIGN KEY (id_partido) REFERENCES Partidos(id_partido) ON DELETE CASCADE,
    FOREIGN KEY (id_jugador_sale) REFERENCES Jugadores(id_jugador) ON DELETE SET NULL,
    FOREIGN KEY (id_jugador_entra) REFERENCES Jugadores(id_jugador) ON DELETE SET NULL
);

-- Creación de la tabla Entrenadores
CREATE TABLE IF NOT EXISTS Entrenadores (
    id_entrenador INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(255) NOT NULL,
    nacionalidad VARCHAR(255) NOT NULL,
    fecha_nacimiento DATE NOT NULL
);

-- Creación de la tabla Contratos
CREATE TABLE IF NOT EXISTS Contratos (
    id_contrato INT AUTO_INCREMENT PRIMARY KEY,
    id_jugador INT,
    id_equipo INT,
    id_entrenador INT,
    fecha_inicio DATE NOT NULL,
    fecha_fin DATE NOT NULL,
    salario DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (id_jugador) REFERENCES Jugadores(id_jugador) ON DELETE CASCADE,
    FOREIGN KEY (id_equipo) REFERENCES Equipos(id_equipo) ON DELETE CASCADE,
    FOREIGN KEY (id_entrenador) REFERENCES Entrenadores(id_entrenador) ON DELETE SET NULL
);


```

### Diseño de Triggers

Diseña 9 triggers que ayuden en la administración de la base de datos con las siguientes condiciones:

#### Tres triggers deben ejecutarse después de una inserción.

Trigger para actualizar el número de goles de un jugador tras insertar un gol


``` sql
DELIMITER //
CREATE TRIGGER AfterGoalInsert
AFTER INSERT ON Goles
FOR EACH ROW
BEGIN
   UPDATE Jugadores SET goles = goles + 1 WHERE id_jugador = NEW.id_jugador;
END
DELIMITER ;

```

``` sql
DELIMITER //
CREATE TRIGGER AfterMatchInsert
AFTER INSERT ON Partidos
FOR EACH ROW
BEGIN
   UPDATE Equipos SET partidos_jugados = partidos_jugados + 1 WHERE id_equipo = NEW.id_equipo_local OR id_equipo = NEW.id_equipo_visitante;
END//
DELIMITER ;

```

Trigger para incrementar el contador de partidos jugados por un equipo tras insertar un partido

``` sql

```


#### Tres triggers deben ejecutarse después de una actualización.

Trigger para actualizar el salario de un entrenador al cambiar de equipo

``` sql
DELIMITER //
CREATE TRIGGER AfterCoachUpdate
AFTER UPDATE ON Contratos
FOR EACH ROW
BEGIN
   IF OLD.id_entrenador != NEW.id_entrenador THEN
      UPDATE Entrenadores SET salario = salario + 1000 WHERE id_entrenador = NEW.id_entrenador;
   END IF;
END
DELIMITER ;

```

Trigger para marcar un jugador como inactivo si es transferido y no asignado a un nuevo equipo  

``` sql
DELIMITER //
CREATE TRIGGER AfterPlayerUpdate
AFTER UPDATE ON Contratos
FOR EACH ROW
BEGIN
   IF NEW.fecha_fin < CURDATE() THEN
      UPDATE Jugadores SET activo = 'No' WHERE id_jugador = OLD.id_jugador;
   END IF;
END
DELIMITER ;

```

Trigger para actualizar la estadística de goles en un partido

``` sql
DELIMITER //
CREATE TRIGGER AfterGoalUpdate
AFTER UPDATE ON Goles
FOR EACH ROW
BEGIN
   IF OLD.tipo_gol != NEW.tipo_gol THEN
      UPDATE Partidos SET goles_actualizados = goles_actualizados + 1 WHERE id_partido = NEW.id_partido;
   END IF;
END
DELIMITER ;

```

#### Tres triggers deben ejecutarse después de un borrado.

Trigger para actualizar la plantilla de jugadores de un equipo al borrar un jugador

``` sql
DELIMITER //
CREATE TRIGGER AfterPlayerDelete
AFTER DELETE ON Jugadores
FOR EACH ROW
BEGIN
   UPDATE Equipos SET cantidad_jugadores = cantidad_jugadores - 1 WHERE id_equipo = OLD.id_equipo;
END
DELIMITER ;

```
Trigger para actualizar el número de partidos jugados por equipos al borrar un partido


``` sql
DELIMITER //
CREATE TRIGGER AfterMatchDelete
AFTER DELETE ON Partidos
FOR EACH ROW
BEGIN
   UPDATE Equipos SET partidos_jugados = partidos_jugados - 1 WHERE id_equipo = OLD.id_equipo_local OR id_equipo = OLD.id_equipo_visitante;
END//
DELIMITER ;

```

``` sql

```
#### Tres triggers como máximo ejecutan una sola tarea en la base de datos.

``` sql

```

``` sql

```

``` sql

```

#### Tres triggers como mínimo ejecutan cuatro tareas en la base de datos.

``` sql

```

Trigger tras inserción de un nuevo partido  

``` sql
DELIMITER //
CREATE TRIGGER AfterMatchInsertComplex
AFTER INSERT ON Partidos
FOR EACH ROW
BEGIN
    -- Tarea 1: Actualiza el total de partidos jugados para ambos equipos
    UPDATE Equipos SET partidos_jugados = partidos_jugados + 1 WHERE id_equipo = NEW.id_equipo_local OR id_equipo = NEW.id_equipo_visitante;

    -- Tarea 2: Inserta un registro en una tabla de historial de partidos
    INSERT INTO HistorialPartidos (id_partido, fecha, resultado) 
    VALUES (NEW.id_partido, NEW.fecha, CONCAT(NEW.goles_local, '-', NEW.goles_visitante));

    -- Tarea 3: Actualiza el contador de victorias/empates/derrotas para el equipo local
    IF NEW.goles_local > NEW.goles_visitante THEN
        UPDATE Equipos SET victorias = victorias + 1 WHERE id_equipo = NEW.id_equipo_local;
    ELSEIF NEW.goles_local < NEW.goles_visitante THEN
        UPDATE Equipos SET derrotas = derrotas + 1 WHERE id_equipo = NEW.id_equipo_local;
    ELSE
        UPDATE Equipos SET empates = empates + 1 WHERE id_equipo = NEW.id_equipo_local;
    END IF;

    -- Tarea 4: Actualiza el contador de victorias/empates/derrotas para el equipo visitante
    IF NEW.goles_visitante > NEW.goles_local THEN
        UPDATE Equipos SET victorias = victorias + 1 WHERE id_equipo = NEW.id_equipo_visitante;
    ELSEIF NEW.goles_visitante < NEW.goles_local THEN
        UPDATE Equipos SET derrotas = derrotas + 1 WHERE id_equipo = NEW.id_equipo_visitante;
    ELSE
        UPDATE Equipos SET empates = empates + 1 WHERE id_equipo = NEW.id_equipo_visitante;
    END IF;
END
DELIMITER ;

```

``` sql

DELIMITER //
CREATE TRIGGER AfterPlayerDeleteComplex
AFTER DELETE ON Jugadores
FOR EACH ROW
BEGIN
    -- Tarea 1: Actualiza la cantidad de jugadores en el equipo del jugador borrado
    UPDATE Equipos SET cantidad_jugadores = cantidad_jugadores - 1 WHERE id_equipo = OLD.id_equipo;

    -- Tarea 2: Elimina todos los goles registrados por el jugador
    DELETE FROM Goles WHERE id_jugador = OLD.id_jugador;

    -- Tarea 3: Elimina todas las tarjetas asociadas al jugador
    DELETE FROM Tarjetas WHERE id_jugador = OLD.id_jugador;

    -- Tarea 4: Registra el borrado del jugador en un log de auditoría
    INSERT INTO LogBorradosJugadores (id_jugador, nombre, fecha_borrado) VALUES (OLD.id_jugador, OLD.nombre, NOW());
END
DELIMITER ;

```

#### Tres triggers como mínimo dependen de una condición.
``` sql

```

``` sql

```

``` sql

```
