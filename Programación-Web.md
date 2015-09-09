## Contenido
+ [Etapa 1](#etapa-1): Servicio Web arquitectura REST (CRUD + PATCH) 
+ [Etapa 2](#etapa-2): Back-Office de la aplicación web
+ [Etapa 3](#etapa-3): Front-End de la aplicación web
+ [Convenciones y Configuraciones](#convenciones-y-configuraciones)


***


## Etapa 1
+ Creación de los modelos
+ Creación de los las rutas
  * GET
  * GET BY ID
  * POST
  * PUT
  * PATCH
  * DELETE
+ Agregar Bootstrap
+ Creación de la Vista de Autorización de _clientes_ del servicio web
+ Archivos de configuración del servicio web (Conexión a base de datos y entorno de trabajo)
+ Configurar libreria de logging

## Etapa 2
+ Configurar el [framework web ExpressJS](http://expressjs.com/), como enrutador del Back-Office
+ Utilizar [EJS](http://www.embeddedjs.com/) como motoro de plantillas de Javascript
+ Configurar el template html5 de la interfaz administrativa
+ Asignar llaves de API KEY de forma segura en el lado del cliente en la vista administrativa
+ Consumir la API REST de avaritia

## Etapa 3
+ Agregar un Framework Javascript
+ Configurar el template html5 de la interfaz cliente
+ Asignar llaves de API KEY de forma segura en el lado del cliente
+ Consumir la API REST de avaritia

### Convenciones y Configuraciones
+ Prefijo paginas relacionadas con programación en en la wiki: **pw_**