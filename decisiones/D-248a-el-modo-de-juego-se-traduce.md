---
tipo: decision
id: D-248a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: revision
---
# D-248a · El modo de juego se traduce al del leaderboard en LeaderboardTranslator
- sobre: revisión de clases estáticas de un solo método (grupo H), `Bastion.Server.Host`, CU-25, CU-26, CU-08
- Angel decidió (2026-12-04): `GameModeTranslator.ToLeaderboardGameMode` pasa a `LeaderboardTranslator.ToLeaderboardGameMode`, que usa su ayudante `Translate`, y se borra `Host/Common/GameModeTranslator`. Cambian `MatchHistoryTranslator` y `ProfileTranslator`.
- porqué: `LeaderboardTranslator` ya tenía la tabla inversa (`LeaderboardGameMode` → `GameModeCode`) con los mismos tres modos; la misma tabla estaba partida en dos clases.
- dónde vive: rama `player-directory`, commit 77f4217 en el Mac, fusionado en main con el PR #85 (2026-12-04, 6a82b78).
