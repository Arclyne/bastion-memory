---
tipo: tarea
id: T-149j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-149j · Huecos: no abrir la partida sin canal de avisos
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: al volver a una partida desde el inicio de sesión, la suscripción a los avisos y la vuelta a la partida se lanzan a la vez. Si la suscripción falla, su reintento vive en el menú, que se cierra al abrir la partida; la partida solo reconecta cuando el canal avisa que cayó, y ese aviso nunca llega. El tablero se queda quieto y el servidor lo cree conectado; solo puede abandonar con elo o cerrar el juego a la fuerza.
- propuesta (Claude eligió, sin aprobar): no abrir la partida sin canal, o que la pantalla de partida reintente la suscripción.
- código (desde `bastion/src/`): `Bastion.Client/Screens/Navigator.cs:119-120`; `Bastion.Client/Screens/MainMenu/MainMenuViewModel.cs:152-157, 177-188`; `Bastion.Client.Networking/Notifications/NotificationClient.cs:203-210, 285-290`; `Bastion.Client/Screens/Matches/Connection/MatchConnectionViewModel.cs:78, 409-427`.
- avance (2027-01-02, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#122, sin fusionar: la pantalla de la partida revisa el canal al abrir y, si no lo tiene, empieza a volver. El PR Arclyne/bastion#133, abierto y sin fusionar agrega preguntar cómo va la partida ([[D-399j-el-juego-vuelve-solo-a-la|D-399j]]). Borrar esta tarea cuando se fusione.
- hecho cuando: una partida nunca queda abierta sin canal de avisos
- bloqueada por: nada
