---
tipo: decision
id: D-150a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: interfaz
---
# D-150a · La tarjeta de otro jugador muestra marcador, ultimas partidas y acciones
- Angel decidió (2026-11-30): construir la tarjeta de otro jugador de CU-08 después de CU-27, siguiendo el estándar y con Fable 5.2 como asesor. El marcador sigue D-138a.
- porqué: CU-08 estaba parcial; solo existía la tarjeta propia (D-126a).
- Claude eligió (sin aprobar):
  - `IProfileService.GetProfile` trae en la misma respuesta el código de amigo, el marcador visto desde quien mira (`ViewerWins`, `ShownPlayerWins`, `Draws`) y las últimas partidas (cuántas, ProfilePolicy.RecentSharedMatchCount) terminadas que jugaron juntos, de la más reciente a la más vieja. En la tarjeta propia no se calcula.
  - El marcador lo decide una sola función de dominio, `HeadToHeadPolicy.Decide`, y lo cuenta `HeadToHeadScore.Tally`. El servidor lee todas las partidas juntas cada vez que se abre la tarjeta (`IPlayedMatchRepository.ListSharedFinished`) y las cuenta en memoria.
  - Cada fila dice quién ganó («Ganaste», «Ganó X» o «Tablas»), el modo, cómo terminó y la fecha.
  - Acciones según la relación: agregar (no a un invitado), «Solicitud enviada» desactivado, aceptar, retar y eliminar si son amigos, y reportar. Retar cierra la tarjeta y abre la sala privada para invitar, como desde el menú de amigos; como la presencia no viaja en el perfil (D-126a), se puede retar a un amigo desconectado y el rechazo lo muestra la sala. Eliminar abre el mismo diálogo de confirmación del menú de amigos, encima de la tarjeta. Reportar cierra la tarjeta y abre el diálogo de D-146a sin prueba adjunta.
  - Se abre desde una fila de la clasificación (también la propia y los resultados de búsqueda) y desde «Ver perfil» del menú de un amigo. Faltan el historial y el final de partida (T-61a).
  - Al abrir otra tarjeta se ocultan las acciones de la anterior, y una respuesta que llega tarde se descarta (número de carga en `PlayerCardViewModel`); los encontró la revisión de Fable.
- descartado: guardar el marcador en una tabla; Fable lo vio aceptable sin ella.
- dónde vive: rama `player-card` de Arclyne/bastion (commit c74c479 sobre main 3ca5ddd, con main fusionado en 3e3f36c después del PR #54), PR Arclyne/bastion#56, fusionado en main a5e8dd9 el 2026-11-30 (con el arreglo a7dd47e: el botón de la fila de la clasificación quedaba debajo del texto y no abría la tarjeta). Dominio `Matches/HeadToHead*`; servidor `ProfileQueryService.ReadSharedRecord`, `PlayedMatchRepository.ListSharedFinished` (SQL revisado con `ToQueryString`, sin probar contra la base); cliente `PlayerCardViewModel`, `PlayerCardActionsViewModel`, `SharedMatchRowViewModel`, `PlayerCardView`. No hace falta script de base. Pasan las 2,239 pruebas; en el juego abrió desde amigos (2026-11-30); falta confirmar la clasificación con el arreglo (T-62a). El invitado no ve tarjetas de otros (D-155a).
