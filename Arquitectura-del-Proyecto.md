**Vista Funcional**

La arquitectura base de las aplicaciones Marketplace desde el punto de vista funcional es de tres capas (layers): La capa del Frontend, la capa de los servicios RESTful y la capa del Back-end.
Vista funcional

La capa de Frontend ha sido desarrollada en HTML5 y javascript utilizando el framework AngularJS 1.4 y la librería de estilos bootstrap 3.5. La plataforma usada para soportar el proceso de desarrollo de NodeJS.
La capa de los servicios RESTful se ha desarrollado utilizando el API JAX-RS.
La capa del Backend o lógica de la aplicación se ha desarrollado utilizando EJBs y JPA para el manejo de la persistencia. La base de datos es DerbyDB.
Hay varias librerías utilizadas para el desarrollo de estos marketplace. La siguiente figura ilustra los componentes:


**Componente de manejo de usuarios**: Está conformado por dos partes: una en el frontend y otra en el backend. Este componente se encarga de:
* Proveer plantillas para login, registro y recuperación de contraseña.
* Provee un API para hacer peticiones a los servicios de autenticación.
* Redireccionar cuando el usuario no está autenticado o autorizado.
* Proveer un API genérico para autenticación.
* Proveer un filtro para autorizar peticiones a partir de la URL y el método HTTP.
* Proveer un filtro para autenticar peticiones a partir de un token JWT.
* Proveer un provider de Jersey para establecer el estado de la respuesta a 201.
* Mapear las excepciones EJBException para incluir la causa inicial en el cuerpo de la respuesta.
* Mapear las excepciones WebApplicationException para incluir su mensaje en el cuerpo de la respuesta.
* Proveer un Adapter de JAX-B para serializar y deserializar fechas.
* Proveer un API para obtener el cliente de StormPath usado.

**Componente de manejo de CRUD**: Está conformado por dos partes: una en el frontend (ngCrud) y otra en el backend. Este componente se encarga de:
* Definir los atributos que deben tener todas las entidades de JPA.
* Proveer una clase abstracta con todas las operaciones CRUD para la persistencia. Se puede heredar de esta clase para hacer uso de estas funciones.
* Proveer una estategia de PODAM para generar fechas aleatorias (Solo fecha).
* A partir de un modelo, permite extender controladores para soportar operaciones CRUD de una entidad.
* Proveer una plantilla genérica que se adapte a un modelo para desplegar los campos.

**Vista de desarrollo**

La vista de desarrollo de la aplicación consta de 3 proyectos:
Vista de desarrollo

**Proyecto Maven**: contiene el archivo pom.xml general de la aplicación. Este proyecto define que la aplicación está compuesta de dos módulos: el módulo api y el módulo logic.

**Proyecto API**: contiene los servicios RESTful y el FrontEnd de la aplicación.

**Proyecto Logic**: El proyecto logic contiene los EJBs y la persistencia de la aplicación.
El proceso de construcción y despliegue:

1. **Construcción del BackEnd**: Para construir los proyectos del backend basta con ejecutar clean and build en el proyecto Maven. Dado que este tiene asociados los proyectos api y logic, estos también serán construidos.
2. **Despliegue del FrontEnd**: Inicialmente se debe instalar las dependencias usando el comando bower install. Después de esto, se da click derecho sobre el proyecto api y luego click en "Run" para el despliegue del proyecto.

**Vista de despliegue**

Tanto el FrontEnd como el BackEnd se despliegan en el mismo servidor de aplicaciones, el cual permitirá el acceso a la aplicación a través del protocolo HTTP, soportado por todos los navegadores web.
Vista de despliegue

Este documento está organizado siguiendo cada una de las capas de la arquitectura.