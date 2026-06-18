

### Javadoc

Javadoc es una herramienta de Oracle utilizada para generar documentación de APISI y código fuente en formato HTML a partir del código fuente en Java. El resultado es un conjunto de documentos en formato HTML que pueden ser fácilmente visualizados a través de un navegador web.
#### Existen 3 comentarios
- Comentarios en línea
- Comentarios en bloque
- Comentarios Javadoc

La documentación para Javadoc se incluye entre símbolos de comentarios que empiezan con barra


#### Que se incluye en JavaDoc

#### Para la clase
- Nombre de la clase
- Descripción
- Número de versión
- Nombre de autores
#### Para el método
- Nombre de método
- Tipo de return
- Parametros
- Desc Gral
- Desc Param

### SWAGGER


COMUNICA CON APIS

#### Metodos

- GET / OBTENER RESPUESTA DEL RECURSO
- POST / INDICAR AL RECURSO QUE PROCESE UN PEDIDO
- PUT /  MODIFICAR ESTADO DE UN RECURSO
- DELETE / BORRAR UN RECURSO


Existen distintos tipos de respuesta:

- 200:OK
- 400: Solicitud incorrecta o malformada
- 401: El cliente no está autenticado
- 403: El cliente no tiene permisos para acceder
- 404: El recurso no existe.
- 500: Error en el server.

#### Request: Solicitud de Recurso
- Verbo a realizar
- URI del recurso a consumir
- 