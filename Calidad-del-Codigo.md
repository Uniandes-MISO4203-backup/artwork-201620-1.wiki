# **Resultado del análisis en SonarQube**

El proyecto fue análizado por la herramienta SonarQube y los resultados pueden ser encontrados [aquí](http://157.253.238.75:9000/component_measures/?id=Artwork-Grupo-5)

**Issues**

![Issues](https://drive.google.com/uc?export=view&id=0B2ryeBabRUz-MUhNV2IyX3gzU1U)

![Issues actuales](https://drive.google.com/uc?export=view&id=0B2ryeBabRUz-MjZYNEVTczlrOEU)

* Críticos: Problemas a ser revisados inmediatamente y corregirlos pronto, esfuerzo promedio de 1 día para 78 issues igual a 78 issues/día.
* Mayor: alta potencia de un impacto significativo, esfuerzo promedio de 4 días para 84 issues igual a 21 issues/día.
* Menor: potencia de menor impacto, esfuerzo promedio de 7 horas para 159 issues igual a 20 issues/hora.

Una vez detectados los Issues o problemas dentro del proyecto, se procede a revisar las diferentes medidas que cuantitativamente registran el estado del proyecto, estas se encuentran en las siguientes categorías:

* Confiabilidad. 
* Seguridad.
* Mantenibilidad.
* Duplicidad.

**Confiabilidad**

![Confiabilidad](https://drive.google.com/uc?export=view&id=0B2ryeBabRUz-SG9NZi1WYmp5dVk)

Para todo el proyecto, se tienen 0 Bugs, lo cual indica que tiene un nivel alto de confiabilidad.

**Seguridad**

![Seguridad](https://drive.google.com/uc?export=view&id=0B2ryeBabRUz-cjM0Tkh6RlpKX0U)

Para todo el proyecto, se tienen 38 vulnerabilidades, con un esfuerzo de 6 horas y 20 minutos para corregirlos. La clasificación de “D”, se tiene a razón de que hay al menos 1 vulnerabilidad critica.


**Mantenibilidad**

![Mantenibilidad](https://drive.google.com/uc?export=view&id=0B2ryeBabRUz-Q0s5bkFRRkVzSW8)

Para todo el proyecto, se tienen 283 Code Smells, que indican un grado de afectación en el rendimiento para algunas funcionalidades y se requiere un esfuerzo de 5 días y 6 horas para corregirlos. La clasificación de “A”, se tiene a razón de que el grado de mantenibilidad es aceptable para los artefactos analizados.

**Duplicidad**

![Duplicidad](https://drive.google.com/uc?export=view&id=0B2ryeBabRUz-LUNKY3JxTzZIS28)

Para todo el proyecto, se tiene 13.7% de líneas duplicadas, con 115 bloques duplicados, 1690 líneas duplicadas y 55 archivos duplicados; es un porcentaje pequeño para la magnitud del proyecto, pero es importante verificar el motivo de la duplicidad y utilizar patrones de diseño para corregir y reutilizar código en los componentes afectados.

# **Conclusiones**

Aunque el proyecto cumple satisfactoriamente en muchas métricas, es importante realizar los ajustes respectivos para poder asegurar que el desarrollo realizado cumple los estándares mínimos de calidad y ofrecer un producto acorde a las necesidades del cliente mantenible a largo plazo.