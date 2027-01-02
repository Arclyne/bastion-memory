---
tipo: tarea
id: T-110j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-110j · Huecos: avisar al equipo que se queda sin avisos
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, problema común 1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: con la cuenta abierta en dos equipos, el primero deja de recibir avisos sin saberlo; solo le llega «partida tomada», que escucha la pantalla de partida. Su búsqueda sigue en «Buscando partida». Cuando el otro equipo cierra el juego, el servidor da de baja la cuenta entera: los amigos la ven desconectada, se cancela la búsqueda, su sala se cierra si era anfitrión y en partida queda desconectado. Después todo responde «Algo salió mal» o «Espera un momento»; solo sale cerrando sesión.
- propuesta (Claude eligió, sin aprobar): el menú también escucha el aviso y muestra «Tu cuenta se abrió en otro equipo. Aquí ya no recibes avisos.» con «Usar este equipo»; la búsqueda de ese equipo se cancela.
- código (desde `bastion/src/`): `Bastion.Server.Host/Sessions/NotificationChannelRegistry.cs:87-115, 408-422, 450-468`; `Bastion.Client/Screens/Matches/Connection/MatchConnectionViewModel.cs:81`; `Bastion.Server.Host/Sessions/SessionService.cs:41-43`; `Bastion.Server.Host/Rooms/RoomCleanupService.cs:62-68`.
- relacionado: D-093a (solo la partida).
- corrección (segunda revisión, caso 10, confirmada por Fable): la sala ya no se cierra cuando sale el anfitrión; desde D-153a pasa al siguiente miembro y solo se cierra si estaba solo (`RoomRegistry.cs:162-184`). El primer equipo sigue viendo una sala de la que ya no es parte y que tiene otro anfitrión.
- avance (2026-12-30, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#122, fusionado el 2027-01-02; falta ver en el juego, con dos equipos, los retos, los mensajes privados y las solicitudes. Con eso se borra.
- hecho cuando: el primer equipo sabe que perdió los avisos y tiene una salida; probado con dos clientes de la misma cuenta
- bloqueada por: [[Q-32j-huecos-que-pasa-con-el-primer|Q-32j]]
