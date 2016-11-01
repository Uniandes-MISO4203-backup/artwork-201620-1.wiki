|  | |
|----------------------|--------------------|
|Id caso de uso:| R029c
|Nombre caso de uso:| ver documento de Identidad del Usuario
|Autor: | InnoVart 
|Actor:| Usuario
|Resumen:| Cuando el usuario entra a la vista de su perfil, puede ver su número de identidad registrado en su cuenta.
|Precondiciones: | El usuario debe estar registrado.
|1.|Se deben tener creados usuarios específicos en Stormpath (Los usuarios no serán generados automáticamente)|
|2.|La base de datos no debe tener ningún dato|
|Curso básico de eventos:| 1. El usuario se autentica en la aplicación
|                        | 2. Al cargarse la aplicación se ingresa a la opción de configuración del usuario
|                        | 3. Al ingresar se ve el número de documento de identidad.
|Caminos de excepción: ||