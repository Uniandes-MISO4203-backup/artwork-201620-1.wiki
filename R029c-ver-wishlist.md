|  | |
|----------------------|--------------------|
|Id caso de uso:| R029c
|Nombre caso de uso:| ver wishlist
|Autor: | InnoVart
|Actor:| Usuario
|Resumen:| Cuando el usuario entra a la vista de su perfil, se muestra una lista de 3 items que estén en su wishlist.
|Precondiciones: | El usuario debe estar registrado.
|1.|Se deben tener creados usuarios específicos en Stormpath (Los usuarios no serán generados automáticamente)|
|2.|La base de datos no debe tener ningún dato|
|Curso básico de eventos:| 1. El usuario se autentica en la aplicación
|                        | 2. Al cargarse la aplicación se ingresa a la opción de configuración del usuario
|                        | 3. Al ingresar puede verse una lista de 3 o menos elementos qué estén en su wishlist, el despliegue será de forma aleatoria.
|Caminos de excepción: ||