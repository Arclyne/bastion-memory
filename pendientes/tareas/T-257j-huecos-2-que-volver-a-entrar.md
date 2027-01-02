---
tipo: tarea
id: T-257j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-257j · Huecos 2: que volver a entrar no deje al jugador ausente en su partida
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/38-transversal-cerrar-ventana.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta por consecuencia, muy raro
- qué pasa: al volver a entrar tras un corte sin cierre limpio, el menú lanza a la vez la suscripción a los avisos y la vuelta a la partida. Si la vuelta llega cuando la participación aún figura «conectada», no hace nada; si justo después el servidor nota la caída del canal viejo y ese canal sigue siendo el registrado, marca al jugador como ausente, y nada lo vuelve a conectar. A los 60 s la partida se decide por desconexión mientras él juega (con dos jugadores, tablas o camino más corto sin elo; con cuatro, sale con el peor lugar). Él no ve nada; el rival ve «{0} perdió la conexión» y al final «Partida decidida por desconexión: no cambia el elo ni las estadísticas de nadie.». CU-19 no contempla este orden.
- propuesta (Claude eligió, sin aprobar): hacer en serie la suscripción y la vuelta a la partida en el menú, como ya hace la reconexión dentro de la partida; arregla también «no abrir la partida sin canal de avisos» (resuelta en el PR #122).
- código (desde `bastion/src/`): `Bastion.Client/Screens/Navigator.cs:114-121`; `Screens/MainMenu/MainMenuViewModel.cs:131-144, 246-249, 284`; `Bastion.Server.Host/Sessions/NotificationChannelRegistry.cs:450-467`; `MatchConnectionWatcher.cs:66-73`; `MatchConnectionService.cs:128-148, 210-218`; `MatchCloser.cs:92-110`; para comparar, `MatchConnectionViewModel.cs:333-338`.
- relacionado: [[T-227j-huecos-2-casos-menores-del-canal|T-227j]] (misma inversión para la presencia), [[T-212j-huecos-2-recuperar-la-busqueda-y|T-212j]].
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: la partida se asocia al equipo que vuelve. Falta: una conexión que tarda más de tres segundos y sí llega puede dejar al juego sin avisos.
- hecho cuando: volver a entrar con una partida en curso deja al jugador conectado en ella en cualquier orden de llegada
- bloqueada por: nada
