Arquitectura del Proyecto 

Este frontend ha sido desarrollado en [AngularJS 1.4.9](https://csw-uniandes.gitbooks.io/mp-architecture/content/GLOSSARY.html#angularjs). Ver [Conceptos básicos AngularJS](https://csw-uniandes.gitbooks.io/mp-architecture/content/chapters/angular-concepts.md) El frontend es una aplicación hecha con AngularJS, y se compone por tantos módulos (module en Angular) como conceptos maneja el marketplace. En nuestro ejemplo tenemos 6 módulos: artist, artwork, category, client, item, product.

![Modulos](https://lh5.googleusercontent.com/Ynb9LK32bQ8wsIGfc2rVNZW4M_MEu3gnyW16CE_qIubbFmL7p2m577z5JU4L6bM4VdZuITorflGbPyo=w1050-h703-rw)

Estructura interna de los módulos

Cada uno de los módulos utiliza el ngCrud en sus plantillas. Este maneja una plantilla genérica compuesta por diferentes vistas:crear, ver, listar, editar y eliminar(En la implementación, cada vista corresponde a una directiva, los detalles de las directivas creadas se encuentran [aquí](https://github.com/recursosCSWuniandes/ng-crud/wiki/Extensi%C3%B3n-de-componentes)

Model:
Define la estructura de los datos a desplegar, al igual que la manera de desplegarlos.
Define la URI a la cual se realizarán las peticiones RESTful.
Define los estados del modelo y las vistas asociadas a cada estado.

Controller:
Define el comportamiento que tendrá la vista. Hace uso de Service para enlazar el comportamiento de la vista con las operaciones CRUD.

Template: 
Define la vista para el módulo, los estilos visuales, la estructura de los elementos visuales y conecta dichos elementos con el comportamiento definido en el controlador.
Por ejemplo, la vista funcional del módulo Artwork tiene la siguiente estructura:

![Flow](https://lh6.googleusercontent.com/e0jfIW6Xt-z51NZWaUVdVlO3b20l07HGDLnteSTNOYPNeUn_uv8C3x12IxjzkCuwALmWFKPMmUCmpVU=w1050-h703)

Como ilustra la imagen, el template hace uso del controller para definir el comportamiento de la vista. Así mismo, el controlador hace uso del modelo para establecer la estructura de los datos (y compartir dicha estructura con la vista), para realizar las peticiones RESTful.




