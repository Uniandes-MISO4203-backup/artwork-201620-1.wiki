|  | |
|----------------------|--------------------|
|Id caso de uso:| R029d
|Nombre caso de uso:| ver fecha de nacimiento.
|Autor: | InnoVart 
|Actor:| Usuario
|Resumen:| Cuando el usuario entra a la vista de su perfil, puede ver su fecha de nacimiento registrada en la cuenta.
|Precondiciones: | El usuario debe estar registrado.
|1.|Se deben tener creados usuarios específicos en Stormpath (Los usuarios no serán generados automáticamente)|
|2.|La base de datos no debe tener ningún dato|
|Curso básico de eventos:| 1. El usuario se autentica en la aplicación
|                        | 2. Al cargarse la aplicación se ingresa a la opción de configuración del usuario
|                        | 3. Al ingresar se ve la fecha de nacimiento(DD/MM/YYYY).
|Caminos de excepción: ||