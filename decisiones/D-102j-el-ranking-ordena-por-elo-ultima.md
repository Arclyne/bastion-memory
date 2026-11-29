---
tipo: decision
id: D-102j
fecha: 2026-11-28
autor: jose
estado: vigente
tema: datos
---
# D-102j · El ranking ordena por elo, última partida y cuenta, y pagina con OFFSET
- Jose decidió (2026-11-27):
  - Entran al ranking de un modo los jugadores registrados y activos que ya jugaron las partidas que pide CU-25 RN-01. Los demás ven en su fila cuántas les faltan.
  - El orden es el elo de mayor a menor, luego la última partida de la más antigua a la más reciente (CU-25 RN-05) y al final el id de la cuenta, para que el orden sea único y no cambie entre páginas.
  - Se pagina con `Skip` y `Take` de EF Core (OFFSET en SQL Server). La posición de un jugador es cuántos van delante más uno, contado en una sola consulta.
  - La fila propia sale aunque el jugador no tenga estadísticas en ese modo: se toma la fila inicial del modo.
  - El tamaño de página es `RankingService.PageSize` (aprobado con el código del lote 1).
- porqué: el índice `IX_ModeStatistic_Ranking` ya cubre ese orden, así que no hace falta un script nuevo de base de datos. Sin el desempate por cuenta, dos filas empatadas podían cambiar de página entre una consulta y otra.
- descartado: `ROW_NUMBER` sobre toda la tabla, y una vista o un procedimiento almacenado.
- dónde vive: PR Arclyne/bastion#43 (`ModeStatisticRepository`, `RankingService`).
