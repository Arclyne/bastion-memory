---
tipo: tarea
id: T-220j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-220j · Huecos 2: cancelar la búsqueda al cerrar sesión
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/18-busqueda-salas-salidas.md`, H3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, muy raro
- qué pasa: «Cerrar sesión» no cancela la búsqueda clasificatoria y el servidor tampoco la quita al cerrar la sesión; solo la quita cuando se cierra el canal. Si la partida llega en ese viaje de ida y vuelta, el versus se abre, luego el aviso de sesión cerrada lleva al inicio de sesión y el jugador queda ausente en una partida con elo. Sin texto.
- propuesta (Claude eligió, sin aprobar): que el servidor saque al jugador de la cola (y de la sala) al cerrar su sesión, o que Ajustes cancele la búsqueda antes.
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/Settings/SettingsViewModel.cs:183-219`; `Bastion.Server.Application/.../LogoutService.cs:31-50`; `Bastion.Client/Screens/Navigator.cs:238, 323-333, 406-415`; `Bastion.Server.Host/Matches/MatchConnectionWatcher.cs:66-79`.
- relacionado: [[T-212j-huecos-2-recuperar-la-busqueda-y|T-212j]].
- hecho cuando: cerrar sesión nunca deja una búsqueda viva
- bloqueada por: nada
