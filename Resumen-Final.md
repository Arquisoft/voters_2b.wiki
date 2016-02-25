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
***

Se deben realizar peticiones de votantes con esta estructura `{"email": email, "password": password}` a traves de la dirección:
`<URIServicioWeb>/user`
*  Ej. Empleando una extensión web (como puede ser RESTClient en Firefox o Advanced Rest Client) se podría consultar con:

  ### Consulta de la información en HTML
***
