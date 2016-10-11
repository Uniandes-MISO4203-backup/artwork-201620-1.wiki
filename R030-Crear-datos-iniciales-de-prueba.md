|  | |
|----------------------|--------------------|
|Id caso de uso:| R030
|Nombre caso de uso:| Crear datos iniciales de prueba
|Autor: | InnoVart 
|Actor:| Administrador
|Resumen:| La aplicación debe venir con datos de prueba de todas las entidades
|Precondiciones: | 
|1.|Se deben tener creados usuarios específicos en Stormpath (Los usuarios no serán generados automáticamente)|
|2.|La base de datos no debe tener ningún dato|
|Curso básico de eventos:| 1. El administrador de la aplicación sube la aplicación al servidor que tiene conexión a la base de datos. 
|                        | 2. Al cargarse la aplicación se generaran datos de prueba en la base de datos para las entidades de Artistas (4), Obras de Arte (5 por artista) y Categorías (cantidad por definir).
|                        | 3. Al ingresar a la aplicación cualquier usuario podrá ver e interactuar con los datos creados.
|Caminos de excepción: ||