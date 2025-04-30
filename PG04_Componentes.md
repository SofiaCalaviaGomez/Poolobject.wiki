# Paquetes con defectos
 ## Subsistema con elevada complejidad – com.chess.engine.bitboards
Este paquete refleja una estructura de diseño que tiende a la acumulación de responsabilidades, reflejada especialmente en las clases BitBoard y BitBoardV2. El número elevado de atributos estáticos y operaciones específicas para distintas piezas sugiere una lógica monolítica y fuertemente acoplada, dificultando su extensibilidad y mantenibilidad.

* ### BitBoard.java
Defectos detectados:

Large Class: La clase mantiene un número considerable de atributos estáticos, uno por cada tipo de pieza y color, lo que eleva el tamaño y dispersa su responsabilidad.

Feature Envy: Algunas operaciones dependen excesivamente de detalles internos de otras clases como ChessBitSet, sugiriendo acoplamiento inadecuado.

Data Clumps: Repetición sistemática de patrones como whiteKnights, whiteBishops, etc., que podrían agruparse en estructuras cohesivas.

Justificación con métricas (estimadas):

NLOC > 200 (por múltiples inicializaciones y métodos).

LCOM elevado: métodos acceden a subconjuntos distintos de atributos.

NOA (atributos): > 12, lo que contribuye a complejidad.

* ### BitBoardV2.java
Defectos detectados:

Data Class: Contiene únicamente campos privados con pocos métodos que operen sobre ellos, sirviendo como contenedor de datos sin comportamiento.

*Parallel Inheritance Hierarchies (incipiente): La coexistencia de BitBoard y BitBoardV2 puede indicar una duplicación funcional o superposición de modelos.

* ### ChessBitSet.java
Defectos detectados:

Primitive Obsession: Uso intensivo de BitSet como forma de representar estados de juego, con métodos manuales para manipularlos, lo que puede dificultar pruebas o reutilización.

Long Method (potencial): Métodos como shiftLeft o shiftRight manipulan a bajo nivel arrays de longs, incrementando complejidad ciclomática.

* ###  Move.java
Defectos detectados:

Data Class: Similar a BitBoardV2, actúa más como DTO (Data Transfer Object), sin comportamiento sustancial.

Speculative Generality: Podría estar sobrediseñada para necesidades que no están claras en este contexto específico.