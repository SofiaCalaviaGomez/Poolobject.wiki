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

## Complejidad estructural media – com.chess.engine.classic.board
Este paquete contiene varias clases fundamentales para la representación del tablero y sus movimientos, como Board, Move, BoardUtils y MoveTransition. Aunque el diseño parece más modular que el del paquete bitboards, se pueden identificar varios defectos relevantes.

* ### Board.java
Defectos detectados:

Large Class: Como clase central del modelo, mantiene y gestiona muchos aspectos del estado del juego, lo que eleva su complejidad.

Divergent Change: Posible indicio de múltiples responsabilidades. Cambios en las reglas del juego o en la representación del tablero pueden impactar simultáneamente varios métodos.

Shotgun Surgery (potencial): Cualquier cambio en el modelo puede implicar modificaciones en múltiples clases, dado su rol central.

* ### BoardUtils.java
Defectos detectados:

God Class (incipiente): Almacena múltiples utilidades relacionadas con casillas, validaciones, etc., muchas de las cuales podrían distribuirse en clases más especializadas.

Long Method: Algunas funciones estáticas probablemente contienen múltiples bloques if-else o switch, dificultando su lectura.

* ### Move.java
Defectos detectados:

Middle Man: Puede actuar como intermediario innecesario entre Piece y Board, delegando llamadas en lugar de tener lógica propia relevante.

Speculative Generality: Exceso de abstracción para movimientos que quizás no se implementan completamente (promociones, enroques, etc.).

* ### MoveTransition.java
Defectos detectados:

Data Class: Similar a otros objetos de paso de datos, agrupa información sin mucha lógica asociada.

Feature Envy: Probable dependencia excesiva de Move o Board para acceder a datos que podría gestionar internamente.


## Estructura repetitiva y acoplamiento – com.chess.engine.classic.pieces

Este paquete contiene clases que representan las piezas del ajedrez (Rey, Reina, Peón, etc.), cada una como una subclase de Piece. Aunque el diseño orientado a objetos permite cierta organización, presenta defectos comunes relacionados con duplicación de lógica y posible jerarquía frágil.

* ### Piece.java (clase base abstracta)

Defectos detectados:

Refused Bequest: Algunas subclases pueden no necesitar todo lo que Piece define, indicando una herencia mal aplicada o demasiado amplia.

Speculative Generality: Existen métodos y atributos que parecen definidos para generalizar funciones que solo ciertas piezas requieren.

Primitive Obsession: Uso intensivo de tipos primitivos (como int para posición) en lugar de estructuras más semánticas.

Subclases: King.java, Queen.java, Rook.java, Knight.java, Bishop.java, Pawn.java
Defectos detectados:

Duplicated Code: Alta repetición de lógica en métodos calculateLegalMoves() o similares, donde se replica la verificación de condiciones y generación de movimientos.

Switch Statements: Probable uso de condicionales para manejar diferentes tipos de movimientos, en lugar de polimorfismo puro.

Long Method: Métodos de cálculo de movimientos pueden volverse excesivamente largos y difíciles de mantener.