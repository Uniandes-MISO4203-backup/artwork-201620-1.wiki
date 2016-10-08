**Ramas del repositorio**

Para el versionamiento de la aplicación se van a manejar tres ramas principales y múltiples secundarias correspondientes a cada uno de los requerimientos. A continuación se detalla cada una de estas ramas:

   * Master: Rama donde se suben versiones finales del producto que se entregan al final de cada ciclo. 
   * Desarrollo: Rama de desarrollo donde cada desarrollador sube los cambios correspondientes al desarrollo de los    requerimientos.
   * Sonarqube: Rama para la resolución de issues notificados por Sonarqube.
   * Ramas secundarias: en cada una de estas ramas se realiza el desarrollo de un requerimiento especifico. Posteriormente este desarrollo se debe integrar con la rama de desarrollo. El nombre de la rama debe corresponder con el código del requerimiento (Ej. R024).

**Esquema de trabajo**

El esquema de trabajo en cuanto al manejo del repositorio a lo largo de la iteración se detalla a continuación:

1. Al iniciar la iteración se debe sincronizar master y desarrollo (Deben ser exactamente iguales)
2. Al iniciar el desarrollo de los requerimientos cada desarrollador debe crear una nueva rama a partir de la rama de desarrollo para el desarrollo del requerimiento. 
3. Cuando el desarrollador finalice el desarrollo del requerimiento (Incluyendo pruebas unitarias exitosas) debe integrar sus cambios en la rama de desarrollo.
4.  Cuando se finalicen todos los desarrollos se debe integrar la rama Sonarqube con los cambios existentes en la rama de desarrollo.
5. Se debe realizar la corrección de issues en la rama sonarqube. 
6. Una vez finalizado la corrección de issues se debe integrar la rama sonarqube con la rama Master.

