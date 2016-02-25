# Voters 2b

## Lista de participantes
* Sergio
* Borja
* Marcelo

## 1. Funcionalidades disponibles:
* Consulta de la información del votante, pudiendo realizar la petición en formato: XML, HTML o JSON.

* Cambio de contraseña del votante realizando la petición en JSON.

* Aviso de errores en formato JSON, excepto el caso en el que la petición haya sido en formulada en HTML.

  ### Consulta de la información en JSON
Se deben realizar peticiones de votantes con esta estructura `{"email": email, "password": password}` a traves de la dirección:
`<URIServicioWeb>/user`
 *  Ej. Empleando una extensión web (como puede ser RESTClient en Firefox o Advanced Rest Client en Chrome).

  La respuesta será un mensaje JSON con la siguiente estructura: 
  `{\"email\":\"ej@mail.com\",\"name\":\"Alfonso\",\"nif\":\"455846\",\"poolingState\":1}`.

  ### Consulta de la información en HTML

       <h1>Login</h1>
   <form action="validarse" method="post">
 	<table align="left">
    	<tr> 
    		<td align="right">Email: </td>
	    	<td><input type="text" name="email" align="left" size="15"/></td>
      	</tr>
      	<tr> 
    		<td align="right">Password: </td>
	    	<td><input type="password" name="password" align="left" size="15"/></td>
      	</tr>
      	<tr> 
	    	<td><input type="submit"  value="Send"/></td>
      	</tr>
      </table>

  </form>