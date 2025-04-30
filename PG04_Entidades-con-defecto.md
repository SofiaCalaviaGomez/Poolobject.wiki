En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herramientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

### Paquetes con defectos

C1 | C2 | C3 | C4 | C5 | C6
-- | -- | -- | -- | -- | --
Alta complejidad | Subsistema | [com.chess.engine.bitboards](https://github.com/amir650/BlackWidow-Chess/tree/master/src/com/chess/engine/bitboards) | Líneas 1–250  | >250 violaciones | SourceMeter
Estructura repetitiva | Subsistema | [com.chess.engine.classic.pieces](https://github.com/amir650/BlackWidow-Chess/tree/master/src/com/chess/engine/classic/pieces) | Líneas 1–300 (varios archivos) | Presencia de duplicación | Revisión manual

              

### Clases con defectos

**Defectos dentro de clases- Medibles**

C1 | C2 | C3 | C4 | C5 | C6
-- | -- | -- | -- | -- | --
Large Class | Clase | [com.chess.engine.bitboards.BitBoard](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoard.java) | Líneas 1–250  | NOA > 12, NLOC > 200, LCOM alto | SourceMeter
Data Class | Clase | [com.chess.engine.bitboards.BitBoardV2](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoardV2.java) | Líneas 1–80  | NOA elevado, LCOM bajo | InCode
God Class | Clase | [com.chess.engine.classic.board.BoardUtils](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/BoardUtils.java) | Líneas 1–150  | NLOC > 150, VG alto | SourceMeter

**Defectos dentro de clases- Complejidad innecesaria**

C1 | C2 | C3 | C4 | C5 | C6
-- | -- | -- | -- | -- | --
Feature Envy | Clase | [com.chess.engine.bitboards.BitBoard](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoard.java) | Líneas 50–200 | CBO, LCOM | InCode
Middle Man | Clase | [com.chess.engine.classic.board.MoveTransition](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/MoveTransition.java) | Líneas 1–40 | — | PMD


**Defectos dentro de clases -  Duplicación**


C1 | C2 | C3 | C4 | C5 | C6
-- | -- | -- | -- | -- | --
Duplicated Code | Clase | [com.chess.engine.classic.pieces.Rook](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/pieces/Rook.java) | Líneas 25–80 | — | PMD
Duplicated Code | Clase | [com.chess.engine.classic.pieces.Queen](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/pieces/Queen.java) | Líneas 25–80 | — | PMD



**Defectos dentro de clases -  Lógica condicional**


C1 | C2 | C3 | C4 | C5 | C6
-- | -- | -- | -- | -- | --
Long Method | Método | [Queen.calculateLegalMoves()](https://github.com/amir650/blackwidow-chess/blob/master/src/com/chess/engine/classic/pieces/Queen.java) | Líneas 20–60 | VG > 15, NLOC > 40 | PMD



**Defectos entre clases - Datos**


C1 | C2 | C3 | C4 | C5 | C6
-- | -- | -- | -- | -- | --
Data Class | Clase | [com.chess.engine.bitboards.BitBoardV2](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoardV2.java) | Líneas 1–80 | LCOM bajo | InCode
Data Class | Clase | [com.chess.engine.bitboards.Move](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/Move.java) | Líneas 1–40 | — | InCode




**Defectos entre clases – Herencia**


C1 | C2 | C3 | C4 | C5 | C6
-- | -- | -- | -- | -- | --
Refused Bequest | Clase | [com.chess.engine.classic.pieces.Piece](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/pieces/Piece.java) | Líneas 1–100 | DIT alto, LCOM alto | InCode




**Defectos entre clases – Responsabilidad**


C1 | C2 | C3 | C4 | C5 | C6
-- | -- | -- | -- | -- | --
Divergent Change | Clase | [com.chess.engine.classic.board.Board](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Board.java) | Líneas 1–200 | NLOC alto | InCode




**Defectos entre clases- Adecuación al cambio**


C1 | C2 | C3 | C4 | C5 | C6
-- | -- | -- | -- | -- | --
Shotgun Surgery | Clase | [com.chess.engine.classic.board.Board](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Board.java) | Líneas 1–200 | — | Revisión manual




**Defectos entre clases- Biblioteca de clases**


C1 | C2 | C3 | C4 | C5 | C6
-- | -- | -- | -- | -- | --
Speculative Generality | Clase | [com.chess.engine.classic.board.Move](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java) | Líneas 1–50 | — | PMD




### Métodos con defectos


C1 | C2 | C3 | C4 | C5 | C6
-- | -- | -- | -- | -- | --
Long Method | Método | [Queen.calculateLegalMoves()](https://github.com/amir650/blackwidow-chess/blob/master/src/com/chess/engine/classic/pieces/Queen.java) | Líneas 20–60 | NLOC > 40, VG > 15 | PMD

