# RestController
## Es una clase de Spring que maneja las solicitudes HTTP y devuelve respuestas en formato JSON o XML para construir servicios web RESTful. Anotado con @RestController
Controller:

# Controller 
## Es una clase de Spring que maneja las solicitudes HTTP, este componente se encarga de gestionar la lógica de negocio y de dirigir el flujo de control basado en las solicitudes del usuario, pero a diferencia de RestController, puede ser utilizado para construir aplicaciones web tradicionales que devuelven vistas HTML. Anotado con @Controller

# Service:

## Un Service es una capa intermedia que maneja la lógica de negocio y generalmente se comunica con el Repository para acceder y manipular los datos. Se utiliza para gestionar  la funcionalidad y promover la reutilización del código. Anotado con @Service.

# Repository:

## Un Repository es una interfaz de Spring que se utiliza para acceder a la base de datos y realizar operaciones CRUD (Create, Read, Update, Delete) en los datos. este componente abstrae el acceso a datos y proporciona métodos para interactuar con la base de datos, eliminando la necesidad de escribir consultas SQL directamente en el código. Anotado con @Repository.
, .
# Model:

## El Model representa la capa de datos de la aplicación y se utiliza para definir la estructura de los objetos que serán almacenados en la base de datos o utilizados en la lógica de negocio.  En el contexto de Spring, el modelo generalmente se representa mediante clases con anotaciones como @Entity para la persistencia JPA (Java Persistence API).