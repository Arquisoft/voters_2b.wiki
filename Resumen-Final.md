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
Al acceder a la página `<URIServicioWeb>` mediante una petición de tipo GET se recibirá un archivo html con un formulario.

  Después de rellenar los campos de formulario y hacer clic en el botón enviar, el servicio web devolverá los datos solicitados, o si ha habido un error devolverá un html con la causa del mismo.