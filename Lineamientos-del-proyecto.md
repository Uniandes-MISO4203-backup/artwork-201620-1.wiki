1. **Lineamientos de planeación**
 * Elaborar un plan para el equipo y para cada miembro del equipo.
 * Todas las tareas del equipo deben desempeñarse en el ciclo de desarrollo.
 * El promedio de tiempo por tarea .
 * Precisión en el reporte del estado del equipo cada semana
 * Reportes semanales sobre el estado del equipo
 * Los miembros deben actualizarlas tareas oportunamente.
 * Si uno o más miembros del equipo no reportan todos sus datos a tiempo, se reportara respectivamente

2. **Lineamientos de calidad**
 * Se espera que en los desarrollos individuales se tenga en cuenta las condiciones de calidad de sonar. No se deberían hacer commits con imports innecesarios, variables sin utilizar, manejo inadecuado de excepciones o code smells.
 * Para realizar un merge con desarrollo se debe consultar con el equipo y garantizar que Travis esté en verde y se tengan las respectivas pruebas desarrolladas.
 * Las pruebas de funcionalidades nuevas deben cumplir con el 100% de cubrimiento.
 * Cada integrante debe notificar oportunamente su finalización de trabajo para la evaluación de pares.
 * La revisión de pares deberá resultar en el diligenciamiento del formato proporcionado por el líder de calidad.
 * Se espera de cada integrante que realice la documentación de los requerimientos que desarrolla. Caso de uso y especificación del requerimiento.

3. **Lineamientos de desarrollo**
    * **Ramas del repositorio**
        
        Para el versionamiento de la aplicación se van a manejar tres ramas principales y múltiples secundarias   correspondientes a cada uno de los requerimientos. A continuación se detalla cada una de estas ramas:
        + Master: Rama donde se suben versiones finales del producto que se entregan al final de cada ciclo. 
        + Desarrollo: Rama de desarrollo donde cada desarrollador sube los cambios correspondientes al desarrollo de los    requerimientos.
        + Sonarqube: Rama para la resolución de issues notificados por Sonarqube.
        + Ramas secundarias: en cada una de estas ramas se realiza el desarrollo de un requerimiento especifico. Posteriormente este desarrollo se debe integrar con la rama de desarrollo. El nombre de la rama debe corresponder con el código del requerimiento (Ej. R024).

   * **Esquema de trabajo**

        El esquema de trabajo en cuanto al manejo del repositorio a lo largo de la iteración se detalla a continuación:

    1. Al iniciar la iteración se debe sincronizar master y desarrollo (Deben ser exactamente iguales)
    2. Al iniciar el desarrollo de los requerimientos cada desarrollador debe crear una nueva rama a partir de la rama de desarrollo para el desarrollo del requerimiento. 
    3. Cuando el desarrollador finalice el desarrollo del requerimiento (Incluyendo pruebas unitarias exitosas) debe integrar sus cambios en la rama de desarrollo.
    4.  Cuando se finalicen todos los desarrollos se debe integrar la rama Sonarqube con los cambios existentes en la rama de desarrollo.
    5. Se debe realizar la corrección de issues en la rama sonarqube. 
    6. Una vez finalizado la corrección de issues se debe integrar la rama sonarqube con la rama Master.

4. **Lineamientos de diseño web**
 * Se espera que los desarrollos cumplan con las reglas de diseño convenidas por el grupo
 * Cualquier corrección  o ajuste de issues no debe afectar el diseño actual
 * Se espera que cada decisión de diseño que se vaya a tomar sea consultada previamente
 * Se espera que los desarrollos tengan los permisos necesarios para que se desplieguen correctamente
 * Se espera que los desarrollos contribuyan con la usabilidad de la aplicación

5. **Lineamientos de pruebas**
 * Verificar que los requerimientos estén implmentados en las fechas establecidas por cada ciclo.
 * Verificar que cada uno de los requerimientos cuente con su prueba correspondiente.
 * Cordinar la asignación de revisión por pares dentro del equipo de trabajo.
 * Llevar regsistro de los requemirimentos implementados con sus respectivas pruebas.
 * Avisar oportunamente al Líder de proceso y calidad acerca de requerimientos incompletos.
 * Hacer un informe con el reporte del estado de cada uno de los requerimientos(Estado de avance, resultados de puebas).