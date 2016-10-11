|  | |
|----------------------|--------------------|
|Id caso de uso:| R029b
|Nombre caso de uso:| ver dirección de facturación
|Autor: | InnoVart 
|Actor:| Usuario
|Resumen:| Cuando el usuario entra a la vista de su perfil, puede ver la dirección de facturación registrada en su cuenta.
|Precondiciones: | Haber registrado una dirección de facturación en el perfil de usuario.
|1.|Se deben tener creados usuarios específicos en Stormpath (Los usuarios no serán generados automáticamente)|
|2.|La base de datos no debe tener ningún dato|
|Curso básico de eventos:| 1. El administrador de la aplicación sube la aplicación al servidor que tiene conexión a la base de datos. 
|                        | 2. Al cargarse la aplicación se generaran datos de prueba en la base de datos para todas las entidades a excepción del cliente.
|                        | 3. Al ingresar a la aplicación cualquier usuario podrá ver e interactuar con los datos creados.
|Caminos de excepción: ||