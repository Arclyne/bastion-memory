---
tipo: decision
id: D-203a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-203a · Parámetros y propiedades sin leer
- sobre: E-19, D-179a, D-200a; grupos High «Unused parameter (private)», «Non-accessed positional property» y «Parameter is only used for precondition check (private)» del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-03):
  - Las lambdas de evento que no usan sus parámetros los nombran `(_, _)` (E-19): las 4 que marcó Qodana y 2 iguales en `MatchHistoryPanel` que no marcó. La lambda hace falta porque el botón de Gum pide un `EventHandler` y la lambda captura el dato del elemento (el id del icono, la posición del enlace).
  - `FriendRequestService.EnsureBelowFriendLimit` sigue recibiendo el conteo propio: `SendFriendRequest` ya trae la lista y así no se consulta la base dos veces.
  - Se quitan `MatchTally.Lost` y `RankingPaging.QualifiedPlayerCount` del cliente (nadie los lee; el contrato sigue trayendo el valor) y el `MatchId` de los 5 records de avisos de los fakes de pruebas (ninguna prueba lo verifica).
- descartado: pruebas nuevas que verifiquen la partida de cada aviso.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: PR Arclyne/bastion#74 (rama `qodana-full-high`), abierto el 2026-12-03.
