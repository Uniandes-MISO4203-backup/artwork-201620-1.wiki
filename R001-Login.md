|||
|---|---|
|Id caso de uso:| R001   |
|Nombre caso de uso:     | Login |
|Autor:                  | MISO-4203 |
|Actor:                  | Client, Artist|
|Resumen:                | El usuario se autentica en el sistema |
|Precondición:           | El usuario está registrado |
|Curso básico de eventos:| 1. El usuario ingresa a la aplicación y selecciona login. |
|                        | 2. El sistema despliega el formulario de login y password. |
|                        | 3. El usuario ingresa su login y password. |
|                        | 4. El sistema valida la información. |
|Postcondición:          | El usuario está autorizado en la aplicación y despliega los servicios disponibles para el rol del usuario. |
|Caminos de excepción:   | En el paso 4, si las credenciales no son válidas, el sistema vuelve al paso 2|