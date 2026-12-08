---
tipo: decision
id: D-250a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-250a · Las pruebas siguen una técnica por capa y juntan los datos de un mismo efecto
- sobre: 12, E-89, E-90, E-91, D-029j, D-197a
- Angel decidió (2026-12-04): las pruebas siguen una técnica según lo que prueban, se cubren primero los huecos de las reglas del tablero y después se juntan las pruebas que repiten escenario, carpeta por carpeta y corriendo la suite en cada paso.
  - Políticas y validaciones del dominio: particiones de equivalencia y valores límite con `[Theory]`, un caso por partición y los dos lados de cada límite.
  - Reglas del tablero (`WallPolicy`, `PawnMovePolicy`): valores límite en los bordes (fila y columna 0 y última, muro horizontal y vertical) y por número de jugadores (2 y 4).
  - `Match`, servicios y view models: transición de estados, una prueba por transición y por tipo de efecto.
  - Traductores de contratos: un caso por campo o por valor del enum; un texto en inglés y otro en español solo donde el código transforma texto.
  - Un escenario se verifica en una prueba por tipo de efecto: lo que devuelve, lo que guarda, lo que registra en la bitácora, la transacción y lo que notifica. Los datos de un mismo efecto van en una sola aserción (E-91), y los efectos distintos quedan en pruebas separadas para que una falla apunte a una causa.
- porqué: la suite pasó de 695 pruebas (2026-11-17) a 2,359 (D-249a) sin un criterio escrito. 708 pruebas en 272 grupos repetían el mismo Método_Estado y solo cambiaban la aserción (por ejemplo, 9 de `EnterAsGuest_NewGuest_*` en `TestGuestEntryService`), mientras `TestWallPolicy` (8) y `TestPawnMovePolicy` (10) dejaban sin probar la última fila, la columna 0 y el bloqueo del segundo jugador y en cuatro jugadores. Fable revisó el análisis y coincidió en que el problema es el reparto, no la cantidad.
- Claude eligió (sin aprobar): cuando el resultado ya tiene `Equals` (record), la aserción compara el objeto esperado; si no lo tiene, compara una tupla con los datos de ese efecto, sin agregar `Equals` solo para las pruebas (D-029j). El nombre de la prueba consolidada dice el efecto (`EnterAsGuest_NewGuest_ReturnsGuestPlayer`).
- descartado: recortar pruebas que se repiten entre cliente, servidor y dominio (Adapters, Host y Client.Networking no tienen pruebas, y esa repetición es la única red); varias aserciones con comentario en cada grupo (12.3.2 las admite solo en casos puntuales).
- dónde vive: parche `pruebas-criterio/pruebas-criterio.patch` en los archivos del proyecto, hecho en la nube sobre main 9ac7f47 (rama local `tests-by-technique`, sin commit ni push, sin aplicar en el Mac). Solo cambia `tests/` (60 archivos). Se agregaron 21 casos de bordes y bloqueos en `TestWallPolicy` y `TestPawnMovePolicy`, se juntaron 106 grupos de mismo escenario y efecto, y 34 pruebas de inglés o español quedaron solo con el caso en español (las de búsqueda por prefijo, sugerencias de apodo, correo y `Message` se quedan con los dos). Compila sin avisos en las pruebas y pasan las 2,225 pruebas (dominio 547, servidor 736, cliente 942; antes 2,359). Probado al romper `BoardLayout.AreIndexesBelow`: fallan 13 pruebas del tablero.
