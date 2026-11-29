---
tipo: caso
id: CU-25
nombre: Consultar el ranking
prioridad: Must
categoria: Obligatorio
estado: parcial
decisiones: D-101j, D-102j, D-103j, D-104j, D-105j, D-106j
verificado: 2026-11-28 (José: PR Arclyne/bastion#43 compilado, con sus pruebas y una prueba en vivo con dos clientes; main sigue sin este código)
---
# CU-25 · Consultar el ranking
Fuente: `requisitos-bastion/casos/CU-25-consultar-ranking.tex` (no se copia).

## Código
- `Bastion.Domain.Statistics`

## Nota
En main existe `ModeStatistic` con el elo y datos de demostración en `04_insert_leaderboard_demo.sql`, pero ninguna operación de ranking.

El PR Arclyne/bastion#43 (rama `leaderboard`, sin fusionar) construye el caso:
- en el servidor, `ILeaderboardService` en el endpoint `leaderboard`, con `RankingService` y `ModeStatisticRepository`;
- en el cliente, la píldora «Ranking» y `LeaderboardPanel` sobre el menú principal (D-101j);
- en la base, nada nuevo: el índice `IX_ModeStatistic_Ranking` ya cubre el orden (D-102j).

Se probó en vivo el 2026-11-28 con dos clientes y los datos de demostración, incluidas las dos páginas. Lo que faltó probar está en T-27j y lo pendiente en T-28j. Al fusionarse: estado «con código», citar sus tipos y regenerar el mapa.
