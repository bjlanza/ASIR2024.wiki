# Marcas

## Ejemplo Función de Boton

``` html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Prueba Boton password</title>

    <script>
		function mostrarContrasena(){
      		var tipo = document.getElementById("password");
      			if(tipo.type == "password"){
          			tipo.type = "text";
      			}else{
          			tipo.type = "password";
      			}
  		}
	</script>
</head>
<body>
    <input type="password" name="contraseña" id="password" pattern="{8,15}" class="password">
    <button class="btn btn-primary" type="button" 
    onclick="mostrarContrasena()">Mostrar Contraseña</button>
</body>
</html>
```

## Boton misma linea

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulario Radio</title>
</head>
<body>
    
    <form action="nada.php" method="post">
        <input class="radio" type="radio" name="Genero" checked="">Varón. 
        <input class="radio" type="radio" name="Genero"> Mujer
    </form>
</body>
</html>
```