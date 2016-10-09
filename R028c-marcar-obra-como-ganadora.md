|  | |
|----------------------|--------------------|
|Id caso de uso:| R028c 
|Nombre caso de uso:| Marcar una obra como ganadora desde administrador
|Autor: | InnoVart 
|Actor:| Administrador
|Resumen:| El administrador marca una obra como obra ganadora de un premio.
|Precondición: |El usuario debe autenticarse, debe haber al menos una obra de arte y un premio
|Curso básico de eventos:| 1. El usuario ingresa a la aplicación usando caso de uso de R001 
|                        | 2. El usuario selecciona la obra a marcar 
|                        | 3. El usuario indica el premio que desea agregarle a la obra
|Postcondición:| Se agrega el premio a la lista de premios de la obra
|Caminos de excepción: |Un premio solo puede ser agregado a una obra|