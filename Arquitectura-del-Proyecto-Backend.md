# **Implementación servicios REST**

Los conceptos básicos de REST se encuentran [aquí](https://csw-uniandes.gitbooks.io/mp-architecture/content/apirest/el_apirest.md)

**Diseño del API REST del Artwork**

El proceso de diseño del API REST consistió en:

1. Identificar las entidades conceptuales que se quieren exhibir como servicios.

2. Crear una URL para cada recurso (en plural).

3. Categorizar los recursos de acuerdo con:

 * El cliente recibirá una representación del recurso (HTTP GET). Todos los recursos que se accedan vía HTTP GET no deben tener efecto de borde (solo trae una representación del recurso).

 * El cliente modificará o creará el recurso (HTTP POST, PUT, y/o DELETE).

4. Sobre una colección se puede traer todos los elementos de la colección, traer un elemento particular, agregar un elemento particular, Borrar un elemento.

5. Los elementos en las colecciones deben tener una representación en JSON. 

![Rest API](https://lh5.googleusercontent.com/72RmvbY-IaCN11vxCaXgwew4S1hHEnloOo-8unDzdZ3U9C-jcBVyotfAb1H9kDCfSCwrpTCM9nBQKTw=w1299-h595)

Para la documentación del API del Artwork ver el [Read.me](https://github.com/Uniandes-MISO4203/artwork-201620-1/blob/master/README.md)

**Vista general del servicio**

Cuando se realiza una petición al API REST, los datos enviados pasan por diferentes formatos de representación con el fin facilitar la operación con los mismos. Los formatos por los que pasa son:

* JSON: Representación de los datos usado en JavaScript

* DTO: Data Transfer Object. Son POJOs que permiten su serialización y deserialización con JAX-B

* Entity: POJOs anotado con @Entity.

![Representacion API](https://lh3.googleusercontent.com/cM1P3wDT0OKLjJWvQJ9KcKepoS5_OHoGBHzVvMKsQschu72j1aZzRECpJtHJksCn0FQC7IIKIQIzemU=w1299-h595)

**JSON**

JSON es la notación usada en JavaScript para representar objetos. Consiste en encerrar entre llaves el objeto, donde cada atributo puede definirse como llave/valor.

`{`

  `id: 1,`

  `name: 'Pablo Picasso'`

`}`

Inicialmente, el frontend envía los datos en este formato (convertiro a String) al backend. Dado que JSON ya es un estandar para, la mayoría de implementaciones en backend lo soportan.

**DTO**

Los DTO (Data Transfer Object) son POJO anotados con @XmlRootElement de JAX-B, lo cual permite su serialización y deserialización automática.

Cuando el servicio REST recibe una petición HTTP con un objeto JSON, automáticamente JAX-B deserializa el JSON recibido y lo convierte en un objeto Java (en este caso llamados DTO). De esta manera se puede manipular fácilmente la información recibida a través de sus accesores (getters/setters).

**Entity**

La capa de lógica realiza sus operaciones usando entidades de JPA. Estas son POJO anotados con @Entity, lo cual permite a JPA realizar el mapeo con base de datos.

Para proveer a la capa lógica las entidades que requiere, es necesario convertir los datos de los DTO a entidades. Para esto se crean clases **Converter** que realizan conversiones bidireccionales entre estos. De esta manera, la comunicación con la capa de lógica se mantiene, sin dejar a un lado la separación entre la representación de los servicios y de las entidades de base de datos.

**Implementación servicios RESTful en Java**

Para esta implementación se utiliza el API JAX-RS, que ayuda a escribir aplicaciones RESTful tanto en el cliente como en el lado servidor.

JAX-RS usa anotaciones para facilitar el desarrollo y está integrado con Java EE desde la vesión 6.

**Recursos raíz**

Un recurso raíz es un punto de entrada a los recursos del API. Para crearlos con JAX-RS es necesario anotar la clase con @PATH. Esta anotación recibe un parámetro que indica la ruta donde el recursos está localizado. El siguiente es una parte del archivo ArtistResource.java.

`package co.edu.uniandes.csw.artwork.resources;`


`...`

`import javax.ws.rs.Path;`

`...`


`@Path("/artists")`

`...`

`public class ArtistResource {`


`}`


**Métodos sobre los Recursos**

Son métodos java que están ligados a solicitudes HTTP. La asociación se hace a través de las anotaciones @GET, @PUT, …

`@GET`

`public List<ArtistDetailDTO> getArtists() {`

    // Devuelve un listado de artistas

`}`


`@POST`

`public ArtistDetailDTO createArtist(ArtistDetailDTO dto) {`

    // Crea un Artist en base de datos

`}`


**@Consumes y @Produces**

Son anotaciones que indican la representación de los recursos manipulados en los llamados. En nuestro ejemplo, esta representación es en formato JSON.

`@Consumes(MediaType.APPLICATION_JSON)`

`@Produces(MediaType.APPLICATION_JSON)`

`public class ArtistResource {`

    ...

`}`

# **Enterprise Java Beans**

Un EJB de sesión es una clase Java anotada adecuadamente para indicar que tipo de EJB de sesión es. Normalmente este clase implementa una interface de negocio. Esta interface de negocio puede ser utilizada en otro bean para definir una dependencia entre dos beans.

Interface del ejemplo: IArtistLogic

`package co.edu.uniandes.csw.artwork.api;`


`import co.edu.uniandes.csw.artwork.entities.ArtistEntity;`

`import java.util.List;`


`public interface IArtistLogic {`

    public int countArtists();

    public List<ArtistEntity> getArtists();

    public List<ArtistEntity> getArtists(Integer page, Integer maxRecords);

    public ArtistEntity getArtist(Long id);

    public ArtistEntity createArtist(ArtistEntity entity); 

    public ArtistEntity updateArtist(ArtistEntity entity);

    public void deleteArtist(Long id);

`}`


La clase que implementa la interface IArtistLogic es el bean de sesión. En nuestro ejemplo es un bean de sesión sin estado:

Bean de sesión del ejemplo: ArtistLogic

`/**`

`* Clase EJB para el desarrollo de la lógica del negocio y conexión de los`

`* servicios con la capa de datos`

`*/`

`@Stateless`

`public class ArtistLogic implements IArtistLogic {`


     /**

     * Obtiene la lista de los registros de Artist.

     *

     * @return Colección de objetos de ArtistEntity.

     * @generated

     */

    @Override

    public List<ArtistEntity> getArtists() {

        return persistence.findAll();

    }


   /**

     * Se encarga de crear un Artist en la base de datos.

     *

     * @param entity Objeto de ArtistEntity con los datos nuevos

     * @return Objeto de ArtistEntity con los datos nuevos y su ID.

     * @generated

     */

    @Override

    public ArtistEntity createArtist(ArtistEntity entity) {

        persistence.create(entity);

        return entity;

    }

  ...

`}`


**Inyección de Dependencias**

El servicio restful le delega a la capa de EJBs la implementación del servicio de negocio, para esto hace una inyección de la dependencia utilizando una variable del tipo de la interface a referenciar usando la anotación @Inject. En ejecución esta variable será instanciada por el servidor de aplicaciones, con un objeto de la clase con la logica quien implementa la interface. Por ejemplo:

`   /**`

   `* Clase que contiene lo relacionado con el servicio REST`

   `*/`

   `@Path("/artists")`

   `@Consumes(MediaType.APPLICATION_JSON)`

   `@Produces(MediaType.APPLICATION_JSON)`

   `public class ArtistResource {`


       @Context 

       private HttpServletResponse response;


       @Inject

       private IArtistLogic artistLogic;


       /**

       * Se encarga de crear un Artist en la base de datos

       *

       * @param dto Objeto de ArtistDetailDTO con los datos nuevos

       * @return Objeto de ArtistDetailDTOcon los datos nuevos y su ID

       * @generated

       */

      @POST

      @StatusCreated

      public ArtistDetailDTO createArtist(ArtistDetailDTO dto) {

          return new ArtistDetailDTO(artistLogic.createArtist(dto.toEntity()));

      }

       ...

`}`

# **Persistencia con JPA**

JPA es un API de persistencia desarrollada para la plataforma Java EE. JPA se basa en el patrón ORM para no perder las ventajas de la programación orientada a objetos, al interactuar con bases de datos relacionales.
Existen muchas implementaciones de JPA, entre las cuales están EclipseLink, TopLink, Hibernate, Amber, etc. En esta aplicación se usa EclipseLink.

**La base de datos**

**Relaciones entre las entidades**

Para realizar el mapeo entre las entidades de la aplicación y la base de datos, se utilizaron las anotaciones JPA. La figura muestra las anotaciones que se encuentran definidas en el código.

![JPA Entities](https://lh3.googleusercontent.com/i_2ACkrjl-Mjz8eiWc0scZVM93EgLFgb0jDBt0oH2tFUVolRMeP6aEJAl7k4I9lMWlHyWx3RrwnuZSA=w1299-h551)

**Diagrama de la base de datos**

El esquema de base de datos es generado en tiempo de ejecución usando Derby.

**Configuración**

Para configurar el uso de EclipseLink en el proyecto JavaEE, es necesario incluir las dependencias en el POM del proyecto. Esto se realiza añadiendo lo siguiente al archivo pom.xml:

`<dependency>`

    `<groupId>org.eclipse.persistence</groupId>`

    `<artifactId>eclipselink</artifactId>`

    `<version>2.6.2</version>`

`</dependency>`

Adicionalmente, es necesario configurar el acceso a la fuente de datos a la cual se va a acceder. Para esto se crea un archivo llamado persistence.xml en la ruta src/main/resources/META-INF. Este archivo indica a qué base de datos se va a conectar la aplicación y define los comportamientos sobre dicha base de datos.

**Conexión por JDBC Resource**

Para la conexión a la base de datos durante el despliegue, se usará una conexión a un JDBC Resource. Estos Data Source son recursos de GlassFish que permiten mantener activo un pool de conexiones a una fuente de datos. De esta manera, cuando la aplicación necesita acceder a ella, el contenedor GlassFish le provee una de las conexiones ya creadas, mejorando el rendimiento de la aplicación.

`<?xml version="1.0" encoding="UTF-8"?>`

`<persistence version="2.0" xmlns="http://java.sun.com/xml/ns/persistence" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/persistence http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd">`

  `<persistence-unit name="ArtworkPU" transaction-type="JTA">`

    `<provider>org.eclipse.persistence.jpa.PersistenceProvider</provider>`

    `<jta-data-source>java:app/jdbc/Artwork</jta-data-source>`

    `<class>co.edu.uniandes.csw.artwork.entities.ClientEntity</class>`

    `<class>co.edu.uniandes.csw.artwork.entities.ItemEntity</class>`

    `<class>co.edu.uniandes.csw.artwork.entities.ArtworkEntity</class>`

    `<class>co.edu.uniandes.csw.artwork.entities.ArtistEntity</class>`

    `<class>co.edu.uniandes.csw.artwork.entities.ProductEntity</class>`

    `<class>co.edu.uniandes.csw.artwork.entities.CategoryEntity</class>`

    `<properties>`

      `<property name="eclipselink.logging.level" value="FINE"/>`

      `<property name="eclipselink.ddl-generation" value="create-or-extend-tables"/>`

      `<property name="eclipselink.cache.type.default" value="NONE" />`

    `</properties>`

  `</persistence-unit>`

`</persistence>`

En el archivo persistence.xml encontramos la siguiente información:

* **Persistence Unit:** Unidad de persistencia con datos relacionados a la conexión a la fuente de datos.

* **Name**: Nombre de la unidad de persistencia. En este caso se nombró SportClassPU.

* **Transaction-Type**: Cómo se manejará las transacciones. Existe dos opciones, RESOURCE_LOCAL cuando se quiere controlar manualmente las transacciones, y JTA cuando se desea que el contenedor de aplicaciones realice estas acciones automáticamente de acuerdo a su implementación de JTA.

* **JTA Data Source**: Referencia al JNDI Name del recurso definido en el contenedor para mantener un pool de conexiones activo.

* **Logging Level Property**: Nivel de logging a realizar para las transacciones.

* **DDL Generation Property**: Comportamiento para la definición de los datos.

**Entidades**

Las entidades son el mapeo del ORM usado en la aplicación, es decir, JPA. Permite, a partir de objetos, definir cómo será el esquema de la base de datos. En las entidades usan las siguientes anotaciones:

* **@Entity**: Define la entidad como un objeto que debe ser mapeado a la base de datos.

* **@Id**: Identifica un atributo como la llave primaria de la entidad.

* **@GeneratedValue**: Define que el campo es autogenerado y la estrategia para realizar dicha generación.

* **@ManyToOne**: Establece una relación de muchos a uno con respecto a otra entidad.

* **@OneToMany**: Establece una relación de uno a muchos con respecto a otra entidad.

* **@OneToOne**: Establece una relación uno a uno entre dos entidades.

* **@ManyToMany**: Establece una relación muchos a muchos.


