## Conclusiones aplicaciones de identificación de defectos del grupo 1

Analizar la experiencia de identificación de defectos mediante herammientas y la necesidad de revisiones humanas por expertos para evitar falsos negativos.  

## Conclusiones aplicaciones de identificación de defectos del grupo 2

Analizar la experiencia de identificación de defectos mediante herammientas y la necesidad de revisiones humanas por expertos para evitar falsos negativos.  

## Conclusiones aplicaciones de identificación de defectos del grupo 3

Analizar la experiencia de identificación de defectos mediante herammientas y la necesidad de revisiones humanas por expertos para evitar falsos negativos. 

## Conclusiones aplicaciones de identificación de defectos del grupo 4

Analizar la experiencia de identificación de defectos mediante herammientas y la necesidad de revisiones humanas por expertos para evitar falsos negativos.  




## Conclusión de general convergencia

Analizar los datos en común 


## Preguntas
### Pregunta 1
¿Es objetiva la identificación de defectos mediante reglas de detección? Es decir, ¿la
regla de detección puede identificar falsos positivos en las entidades de código?

Las reglas de detección pueden sernos muy útiles para identificar defectos en el
desarrollo de sistemas software, pero no son del todo objetivas.
Se puede afirmar, que el uso de reglas bien diseñadas basadas en buenas prácticas de
programación, nos acercan más a una identificación objetiva, pero aun así, sigue
existiendo la posibilidad de encontrar falsos positivos.
Por ejemplo, puede ser que una clase no cumpla un determinado patrón de diseño,
pero que esto sea válido para el correcto funcionamiento de una aplicación.
Por lo tanto, las reglas de detección no son 100% objetivas y sí pueden producir falsos
positivos

### Pregunta 2
¿Ayudan las métricas a localizar defectos de código?

Sí, las métricas ayudan a localizar los defectos de código, ya que en base a estas se puede
entender la eficiencia y rendimiento del software, asegurando que se cumplan
mínimamente unos estándares. Por ejemplo, nos permiten tanto encontrar fallos de
diseño como código complejo y duplicación de código como analizar la cohesión y el
acoplamiento y realizar futuras revisiones de calidad.

### Pregunta 3
¿Todos los defectos de código pueden ser localizados con métricas de código? Indica algún ejemplo de los obtenidos después de realizar la práctica

No, en nuestro caso, el defecto de comentarios (tipo: dentro de clases, medible), lo
encontramos debido a que en el PMD salían demasiados errores de complejidad, por lo
que realizando una inspección manual del código nos dimos cuenta de que el método
que tenía estos errores podía ser dividido en varios métodos reduciéndose así la
complejidad.
