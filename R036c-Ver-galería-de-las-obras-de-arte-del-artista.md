|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R036c |
|Nombre caso de uso:| Ver galería de las obras de arte del artista |
|Autor: | InnoVart |
|Actor:| Artista|
|Resumen:| El artista edita una obra de arte de su catálogo de obras de artes.
 |
|Precondición: |El usuario debe autenticarse, tener el rol de artista y tener por lo menos una obra de arte en su catálogo. |
|Curso básico de eventos:| 1. El usuario ingresa a la aplicación usando caso de uso de R001 |
|                        | 2. El usuario entra a la opción "Mis obras de arte" |
|                        | 3. El usuario selecciona la opción editar (desplegado como ícono)|
|                        | 4. Se despliega un formulario con la información correspondiente a la obra de arte seleccionada en el paso anterior.|
|                        | 5. El usuario edita la información de la obra de arte seleccionada|
|                        | 6. El usuario selecciona la opción guardar.|
|Postcondición:|  Los cambios de la obra de arte se añaden en la base de datos. |
|Caminos de excepción: | Si el usuario no ingresa los campos obligatorios el sistema no permite guardar la obra de arte.|