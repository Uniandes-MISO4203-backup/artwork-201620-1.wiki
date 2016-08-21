**Arquitectura del Proyecto**

Este frontend ha sido desarrollado en [AngularJS 1.4.9](https://csw-uniandes.gitbooks.io/mp-architecture/content/GLOSSARY.html#angularjs). Ver [Conceptos básicos AngularJS](https://csw-uniandes.gitbooks.io/mp-architecture/content/chapters/angular-concepts.md) El frontend es una aplicación hecha con AngularJS, y se compone por tantos módulos (module en Angular) como conceptos maneja el marketplace. En nuestro ejemplo tenemos 6 módulos: artist, artwork, category, client, item, product.

![Modulos](https://lh5.googleusercontent.com/Ynb9LK32bQ8wsIGfc2rVNZW4M_MEu3gnyW16CE_qIubbFmL7p2m577z5JU4L6bM4VdZuITorflGbPyo=w1050-h703-rw)

**Estructura interna de los módulos**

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


**Vista de desarrollo FrontEnd**

En la carpeta Web Pages del proyecto Artwork.api se almacenan todos los archivos relacionados con el front-end. Dentro de esta carpeta encontramos los siguientes elementos:

index.html: 

Punto de entrada para la aplicación web. Es el encargado de cargar las librerías javascript necesarias para el funcionamiento de la aplicación. Además define un diseño genérico que estará presente en todas las vistas de la aplicación.

Carpeta src:

Contiene el código fuente de la aplicación AngularJS. Dentro de esta carpeta se encuentran dos elementos:

app.js: 

Este archivo es el encargado de crear la aplicación principal (que tendrá dependencias a los demás módulos).

auth.js:

Este archivo se encarga de mostrar el menú correcto según el Rol del usuario conectado.

Carpeta modules:

Contiene los archivos Javascript necesarios para definir el comportamiento de la aplicación. Dentro de esta carpeta, se encuentra una subcarpeta por cada módulo existente, dentro de las cuales se pueden hallar los siguientes tipos de archivo:

*.mod.js:

Archivos de configuración del módulo.

*.ctrl.js: 

Archivos con los controladores del módulo.

*.tpl.html: 

Plantillas propias del módulo.

Carpeta instance:

Define el comportamiento que puede tener una instancia de un modulo (ver, editar, eliminar) .

Carpeta list: 

Define el compartimiento de la lista o galería de un modulo.

Carpeta new:  

el comportamiento para crear una nueva instancia de un modulo.

![Desarrollo](https://lh6.googleusercontent.com/5V1_j1970InMikIovWOJ0e56vE0sLO4iLWV9Bhw50eAANOFIdqjbCtAifNr2c8Fm4OJfqGJ5TV1llOA=w1050-h703)


**Arquitectura de Artwork**

La aplicación de Artwork se encuentra estructurada por funcionalidad, donde para cada funcionalidad existe un módulo asociado.


![Modulo](https://lh4.googleusercontent.com/WoOQIlwj8wQME98X7wgUCtb0GsE_inSxbIkGFtIwSZpAUdK7FebQEDt2VmZgT1WVYDwegbRpIStpeeo=w1050-h703)



Controlador

Cada módulo cuenta con al menos un controlador en el archivo modulo.ctrl.js, el cual define el comportamiento de la aplicación a partir de un API que expone a las plantillas. Por ejemplo, es en el controlador donde se define que, al cargar la vista, se pida al servidor (a través deRestangular) la lista de los productos disponibles. Igualmente es el controlador quien define lo que debe suceder una vez se recibe una respuesta desde el servidor.

Configuración del módulo

Cada módulo cuenta también con un archivo modulo.mod.js. Este archivo está destinado para la definición y configuración del módulo. En él encontramos normalmente los siguientes tres elementos:
Declaración del módulo, estableciendo sus dependencias.
Definición de la URL a la cual deben hacerle las peticiones desde el servicio REST (Contexto)
Definición del modelo de la vista, el cual determina la estructura de la información a desplegar.
Definición de los diferentes estados de un modulo.

Definición de estados

Para el modulo de Artwork se crea un estado por cada funcionalidad, esto quiere decir que se crea una URL para acceder a crear, eliminar, ver o listar un Book, así mismo se define un estado para las relaciones que tenga Artwork.
![Estados](https://lh4.googleusercontent.com/4AP954p1FaAtqxzF09y3Y_FAbvkk-627Xr-HPBcgqgjvy7A65B8fHoSXSwcAwZ5xET5H5gzLr30TBYU=w1050-h703-rw)


