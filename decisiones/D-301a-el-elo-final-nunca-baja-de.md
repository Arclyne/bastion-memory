---
tipo: decision
id: D-301a
fecha: 2026-12-09
autor: angel
estado: vigente
tema: reglas
---
# D-301a · El elo final nunca baja de cero
- sobre: CU-18, [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]]
- Angel decidió (2026-12-09, en la tarjeta «¿Le ponemos piso al elo?», opción «Piso en 0»): `EloPolicy.CalculateFinalElo` no deja que el elo final quede por debajo de cero, con la constante nueva `LowestElo` de la misma clase (aún no está en main, así que `codigo/valores.md` no la tiene). Antes el resultado se pasaba a `short` sin límite y un jugador con elo bajo podía quedar en negativo.
- porqué: la revisión del valor de las pruebas (`auditoria-frameworks/valor-pruebas.md` en los archivos del proyecto, hueco 10) encontró que ninguna prueba usaba un elo cerca de 0 y que la regla no existía.
- Claude eligió (sin aprobar): el piso vive en `EloPolicy` (de ahí salen el elo final de la participación y el cambio que guarda `ModeStatistic`). Prueba `TestEloPolicy.CalculateFinalElo_EvenLossNearZero_NeverGoesBelowZero` con los dos lados del límite (10 y 16 llegan a 0, 17 llega a 1). Comprobado: quitar el `Math.Max` hace fallar la prueba.
- descartado: dejarlo sin piso; un piso distinto de 0.
- dónde vive: `src/Bastion.Domain/Statistics/EloPolicy.cs`, rama local `board-rule-tests` (nube, desde main 04ec6b2), sin commit; parche en `pruebas-plan/` de los archivos del proyecto.
