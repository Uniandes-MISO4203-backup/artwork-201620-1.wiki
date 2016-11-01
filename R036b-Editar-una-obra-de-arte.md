|  | |
|----------------------|-------------------------------------------|
|Id caso de uso:| R036a |
|Nombre caso de uso:| Editar una obra de arte |
|Autor: | InnoVart |
|Actor:| Artista|
|Resumen:| El artista edita una obra de arte de su catálogo de obras de artes.
 |
|Precondición: |El usuario debe autenticarse, tener el rol de artista y tener por lo menos una obra de arte en su catálogo. |
|Curso básico de eventos:| 1. El usuario ingresa a la aplicación usando caso de uso de R001 |
|                        | 2. Mis obras de arte |
|                        | 3. El usuario selecciona la opción agregar una obra de arte|
|                        | 4. Se despliega un formulario para ingresar la obra de arte.|
|                        | 5. El usuario ingresa la información de la obra de arte a ingresar|
|                        | 6. El usuario selecciona la opción guardar.|
|Postcondición:|  La obra de arte se añade en la base de datos. |
|Caminos de excepción: | Si el usuario no ingresa los campos obligatorios el sistema no permite guardar la obra de arte.|