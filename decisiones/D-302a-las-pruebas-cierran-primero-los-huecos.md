---
tipo: decision
id: D-302a
fecha: 2026-12-09
autor: angel
estado: vigente
tema: estandar
---
# D-302a · Las pruebas cierran primero los huecos de reglas y seguridad
- sobre: 12, [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]], [[D-275j-cada-lote-de-pruebas-decide-que|D-275j]], [[T-94j-rehacer-el-plan-de-pruebas-de|T-94j]], [[D-301a-el-elo-final-nunca-baja-de|D-301a]]
- Angel decidió (2026-12-09, «okay hazlo» sobre el plan «Plan para que las pruebas de Bastion prueben el juego»): antes de borrar o juntar pruebas se agregan las que cierran los huecos de las reglas del juego y de la seguridad de Adapters, y se mide con mutaciones. Borrar (D-273j) y juntar (T-94j) van después.
- porqué: la revisión `auditoria-frameworks/valor-pruebas.md` (archivos del proyecto, main 04ec6b2) encontró 41 pruebas para las reglas del tablero y cambios de una línea que no rompían ninguna prueba: un muro que encierra al 2.º, 3.º o 4.º jugador, el turno que no salta a quien salió en cuatro jugadores, el peón de quien salió, un solo lado del salto diagonal, la última ranura, el reloj al poner muro, la espera de tablas y la segunda desconexión. Se comprobó en main: con `WallPolicy` revisando solo al primer jugador pasan las 8 pruebas de `TestWallPolicy`.
- Claude eligió (sin aprobar):
  - Domain.Tests (de 605 a 649 casos): `TestWallPolicy` (ranuras del borde en 9×9 y 7×7, horizontal y vertical, índice −1, medio solape antes del muro puesto, cruce en los dos sentidos, encierro del 2.º, 3.º y 4.º); `TestPawnMovePolicy` (las 4 esquinas, los dos lados del salto diagonal con `Assert.Superset`, salto de lado y hacia atrás, diagonal en un salto de lado); `TestMatch` (turno tras una salida, vuelta del 4.º al 2.º, tablero sin el peón de quien salió, 2.ª y 3.ª meta, mover en partida terminada, muro con reloj agotado, reloj agotado con 2 de 4, reloj tras gastar tiempo); `TestMatchDraw` (solo cuentan las jugadas propias, aceptar estando en espera); `TestMatchDisconnection` (segunda caída); `TestEloPolicy` (piso y cuatro jugadores con resultados mixtos).
  - Proyecto nuevo `tests/Bastion.Server.Adapters.Tests` (28 casos, sin base de datos): `Security/TestTotpTwoFactorProvider` (RFC 6238 apéndice B, los 6 últimos dígitos), `TestBase32Encoder` (RFC 4648 sección 10, sin relleno), `TestAesGcmSecretProtector` y `TestPasswordHasher`, con `Fakes/FakeSecretProtector`. El hilo de NSubstitute y Testcontainers crea aparte `Bastion.Server.Adapters.Persistence.Tests`, que necesita Docker.
  - `HasPathToGoal_PawnEnclosed_ReturnsFalse` se queda: es la única prueba directa del lado falso de `HasPathToGoal`.
  - Cada prueba nueva se comprobó rompiendo a propósito la línea que protege (20 cambios); todas fallaron. Pasa la solución completa sin avisos nuevos.
- sin resolver: Stryker.NET 5.2.0 (herramienta global, sin tocar el proyecto) no dio un resultado confiable con xunit v3: la captura de cobertura falló, 446 de 578 mutantes quedaron como tiempo agotado y marcó como sobrevivientes cambios que las pruebas sí detectan (por ejemplo `boardSize / BoardHalves` → `*` en `BoardLayout`). Por eso la comprobación se hizo con los cambios a mano. Medir con mutaciones queda abierto hasta revisar el soporte de Stryker para xunit v3.
- descartado: borrar primero (no se sabría qué deja de detectarse); la prueba punta a punta de Application ahora (choca con la rama que cambia los fakes; queda en una tarea).
- dónde vive: rama local `board-rule-tests` en la nube desde main 04ec6b2, sin commit. Parche `pruebas-plan/pruebas-plan.patch` en los archivos del proyecto.
