---
tipo: decision
id: D-127a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: interfaz
---
# D-127a · El historial de CU-26 se abre desde la tarjeta propia en un panel lateral
- Angel decidió (2026-11-29): hacer CU-26 junto con CU-23 «para cerrar todo lo del perfil», siguiendo el estándar y con Fable como asesor.
- porqué: la tarjeta propia (D-126a) había dejado «Historial» pendiente.
- Claude eligió (sin aprobar):
  - «Historial» es un botón de la tarjeta propia; abre un panel lateral como el del ranking y cierra la tarjeta y los otros paneles;
  - filtros por modo (todos, clásico, cuatro, rápido) y por final (todos, meta, reloj, tablas, abandono); «abandono» junta abandonar y rendirse (D-090a);
  - páginas de 10 partidas, de la más reciente a la más vieja; solo cuentan partidas terminadas en las que el jugador tiene resultado;
  - cada fila muestra resultado (la derrota por reloj se dice aparte), rivales, modo · final · duración · fecha y el cambio de elo («Sin elo» en partidas amistosas);
  - los invitados también ven su historial; con filtros sin resultados se ofrece «Quitar filtros» y sin partidas, «Buscar partida»;
  - en la aplicación las clases se llaman `PlayedMatch*` para no chocar con `MatchHistory*` del contrato.
- descartado: el menú del rival (FA-04) y el estado vacío propio del invitado; quedan en T-40a.
- dónde vive: en main por el PR Arclyne/bastion#49 (92c4c5b). Servidor: `IMatchHistoryService.ListMatchHistory`, `PlayedMatchService`, `IPlayedMatchRepository`/`PlayedMatchRepository`, `MatchHistoryTranslator`. Cliente: `IMatchHistoryClient`, `Screens/MainMenu/History/` (`MatchHistoryViewModel`, `MatchHistoryPanel`, `MatchHistoryRowView`, `HistoryText`). Pasan las 1,850 pruebas (2026-11-29); nadie ha abierto el juego (T-42a).
- acotada por D-155a (2026-11-30): los invitados no ven historial (D-131j); lo demás sigue vigente.
