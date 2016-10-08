Para el versionamiento de la aplicación se van a manejar tres ramas principales y múltiples secundarias correspondientes a cada uno de los requerimientos. A continuación se detalla cada una de estas ramas:
   * Master: Rama donde se suben versiones finales del producto que se entregan al final de cada ciclo. 
   * Desarrollo: Rama de desarrollo donde cada desarrollador sube los cambios correspondientes al desarrollo de los    requerimientos.
   * Sonarqube: Rama para la resolución de issues notificados por Sonarqube.
   * Ramas secundarias: en cada una de estas ramas se realiza el desarrollo de un requerimiento especifico. Posteriormente este desarrollo se debe integrar con la rama de desarrollo. El nombre de la rama debe corresponder con el código del requerimiento (Ej. R024).

El esquema de trabajo en cuanto al manejo del repositorio a lo largo de la iteración se detalla a continuación:
1. Al iniciar la iteración se debe sincronizar master y desarrollo (Deben ser exactamente iguales)
2. Cada desarrollador debe crear una nueva

