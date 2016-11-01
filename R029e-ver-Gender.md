|  | |
|----------------------|--------------------|
|Id caso de uso:| R029e
|Nombre caso de uso:| ver género del usuario.
|Autor: | InnoVart 
|Actor:| Usuario
|Resumen:| Cuando el usuario entra a la vista de su perfil, puede ver el género que registró en el formulario de registro.
|Precondiciones: | El usuario debe estar registrado.
|1.|Se deben tener creados usuarios específicos en Stormpath (Los usuarios no serán generados automáticamente)|
|2.|La base de datos no debe tener ningún dato|
|Curso básico de eventos:| 1. El usuario se autentica en la aplicación
|                        | 2. Al cargarse la aplicación se ingresa a la opción de configuración del usuario
|                        | 3. Al ingresar se el dato de genero del usuario (MALE/FEMALE).
|Caminos de excepción: ||