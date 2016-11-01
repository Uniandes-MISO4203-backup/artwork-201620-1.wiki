|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R036d |
|Nombre caso de uso:| Borrar una obra de arte |
|Autor: | InnoVart |
|Actor:| Artista|
|Resumen:| El artista borra una obra de arte de su catálogo de obras de arte.
 |
|Precondición: |El usuario debe autenticarse, tener el rol de artista y tener por lo menos una obra de arte en su catálogo. |
|Curso básico de eventos:| 1. El usuario ingresa a la aplicación usando caso de uso de R001 |
|                        | 2. El usuario entra a la opción "Mis obras de arte" |
|                        | 3. El usuario selecciona la opción borrar (desplegado como ícono) de una obra de arte especifica.|
|                        | 4. El usuario despliega un mensaje de confirmación de la eliminación.|
|                        | 5. Si la selección es afirmativa se elimina la obra de arte de la galería.|
|Postcondición:|  Se elimina la obra seleccionada de la base de datos y del catálogo de obras del artista.|
|Caminos de excepción: | |