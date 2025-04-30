## Preguntas
### Pregunta 1
**¿Es objetiva la identificación de defectos mediante reglas de detección? Es decir, ¿la regla de detección puede identificar falsos positivos en las entidades de código?**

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
**¿Ayudan las métricas a localizar defectos de código?**

Sí, las métricas ayudan a localizar los defectos de código, ya que en base a estas se puede
entender la eficiencia y rendimiento del software, asegurando que se cumplan
mínimamente unos estándares. Por ejemplo, nos permiten tanto encontrar fallos de
diseño como código complejo y duplicación de código como analizar la cohesión y el
acoplamiento y realizar futuras revisiones de calidad.

### Pregunta 3
**¿Todos los defectos de código pueden ser localizados con métricas de código? Indica algún ejemplo de los obtenidos después de realizar la práctica**

No, en nuestro caso, el defecto de comentarios (tipo: dentro de clases, medible), lo
encontramos debido a que en el PMD salían demasiados errores de complejidad, por lo
que realizando una inspección manual del código nos dimos cuenta de que el método
que tenía estos errores podía ser dividido en varios métodos reduciéndose así la
complejidad.

### Pregunta 4
**Respecto a la herramienta InCode ¿Qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?**

_Fortalezas:_
1. La herramienta se basa en métricas orientadas a objetos para detectar defectos de diseño, lo que la hace efectiva para identificar problemas como la duplicación de código, la violación de la encapsulación y la presencia de métodos en clases inapropiadas.
2. Además, ayuda a los desarrolladores a comprender y evaluar la calidad del diseño de un proyecto, lo que puede mejorar la eficiencia y la confiabilidad del software.

_Debilidades:_
1. Aunque se trate de una herramienta efectiva para detectar algunos defectos de diseño, puede ser insuficiente para detectar otros como el "Shotgun Surgery" y el "Divergent Change", que requieren considerar las probabilidades de propagación de un cambio en el diseño.
2. La herramienta no tiene en cuenta explícitamente la información de estereotipos UML, que puede ser útil en el proceso de identificación de defectos de diseño.
3. InCode puede requerir una formación adicional en los desarrolladores para utilizarla de manera efectiva, lo que puede ser un obstáculo para su adopción en algunos entornos.

### Pregunta 5
**Respecto a la herramienta PMD ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?**

_Fortalezas_:

1. Integración con IDEs: hemos podido integrarlo en eclipse y realizar el análisis desde el mismo IDE, lo cual nos facilita mucho su uso y la identificación de los defectos en el mismo código fuente.

2. Amplia gama de reglas ya predefinidas: PMD nos ha proporcionado muchas reglas ya predefinidas por el propio software sin necesidad de establecerlas nosotros.

3. Configuración muy extensa: hemos podido observar que se pueden personalizar las reglas y definir reglas propias, que en este caso no ha sido necesario, pero que es un punto fuerte en cuanto a detección de defectos.

4. Interfaz de fácil uso: tiene una interfaz muy fácil de usar y muy intuitiva.

_Debilidades_:

1. Limitación de detectar problemas complejos: PMD es una herramienta muy útil para detectar defectos comunes o establecidos por reglas, pero aquellos defectos que se salgan de estos patrones, PMD no es capaz de detectarlos.

2. Falsos positivos: Al ser un analizador de código estático, esto tiene varios problemas, uno de ellos es que puede lanzar falsos positivos, lo que se traduce en posibles errores que realmente no lo son, y esto puede suponer el tener que comprobar si los errores son o no verídicos.