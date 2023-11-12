# RestController
##  Es una clase de Spring que maneja las solicitudes HTTP y devuelve respuestas en formato JSON o XML para construir servicios web RESTful. Anotado con @RestController
# Controller
## Este componente se encarga de gestionar la lógica de negocio y de dirigir el flujo de control basado en las solicitudes del usuario. Anotado con @Controller.
# Service
## Un Service es una capa intermedia que contiene la lógica de negocio de una aplicación. Se utiliza para manejar  la funcionalidad y promover la reutilización del código. Anotado con @Service.
# Model
## El Model representa la capa de datos de la aplicación y se utiliza para definir la estructura de los objetos que serán almacenados en la base de datos o utilizados en la lógica de negocio. el modelo generalmente se representa mediante clases con anotaciones como @Entity.
# Repository
## Un Repository es una interfaz de Spring que se utiliza para acceder a la base de datos y realizar operaciones CRUD (Create, Read, Update, Delete) en los datos. Anotado con @Repository. En este proyecto utilizamos objetos Fake para esta primera versión posteriormente evolucionaremos al uso de Bases de datos.