---
tipo: decision
id: D-243a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: interfaz
---
# D-243a · Se quita Buscar partida del panel de ranking
- sobre: panel de ranking del menú principal (CU de ranking, D-101j), `LeaderboardPanel`, `LeaderboardViewModel`
- Angel decidió (2026-12-04): se quita el botón «Buscar partida» que salía al pie del ranking cuando la fila propia estaba sin clasificar. Se borra con él lo que quedó sin uso: `CreateFindMatch` y `HandleFindMatchClick` de `LeaderboardPanel`, el parámetro `MatchSearchViewModel` de su constructor, `LeaderboardViewModel.IsOwnRowUnqualified` con sus dos pruebas, y el texto `LeaderboardFindMatch` de `Strings.resx`, `Strings.es-MX.resx` y `Strings.Designer.cs` (D-200a).
- porqué: «no sirve de nada»: el menú ya tiene su propio «Buscar partida» grande a la izquierda, así que el del ranking repetía la misma acción en la misma pantalla.
- Claude eligió (sin aprobar): no dejar nada en su lugar; la fila propia sigue diciendo «Sin clasificar · faltan N partidas».
- dónde vive: rama `remove-leaderboard-find-match`, commit 4a450b8, sobre main 9ac7f47 (PR #83); PR #84 abierto (2026-12-04). Compila con 0 avisos y pasan las 98 pruebas del ranking. Sin probar en el juego.
