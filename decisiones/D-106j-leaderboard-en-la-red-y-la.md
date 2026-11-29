---
tipo: decision
id: D-106j
fecha: 2026-11-28
autor: jose
estado: vigente
tema: nombres
---
# D-106j · Leaderboard en la red y la pantalla, Ranking por dentro
- Jose decidió (2026-11-27):
  - En el contrato y en la pantalla se dice «Leaderboard» (`ILeaderboardService`, `LeaderboardPanel`).
  - En Application y en Client.Networking se dice «Ranking» (`RankingService`, `RankingPage`), para no repetir los nombres del contrato.
  - «Qualified» es el jugador que ya entra al ranking (RankingPolicy). «Ranked» se queda para la partida clasificatoria.
  - Los tipos de datos no llevan Request ni Response (estándar v2.6, sección 2.14.4): `LeaderboardSelection` y `LeaderboardSearchTerm`.
- porqué: «Standings» chocaba con `PlayerStanding` de partidas, y el estándar pide no usar sufijos de transporte en los tipos.
- descartado: «Standings» dentro del servidor y del cliente de red; `LeaderboardRequest` y `LeaderboardSearchRequest`.
- dónde vive: PR Arclyne/bastion#43.
