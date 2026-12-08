---
tipo: decision
id: D-146a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: interfaz
---
# D-146a · Se reporta desde la sala la partida y amigos
- Claude eligió (sin aprobar; Fable 5.2 revisó el cliente y se aplicaron sus observaciones): el diálogo de reporte (prototipo `p21_reportar` del lienzo, página perfil) se abre desde tres lugares: la tarjeta del asiento en la sala privada (prueba: la sala), un botón por rival en el panel de jugadores de la partida (prueba: la partida) y el menú de un amigo (sin prueba). El invitado no ve la opción. La respuesta dice enviado, duplicado, límite con minutos, jugador no disponible, error del servidor (vuelve al formulario) o «no sabemos si llegó» al perder la conexión; nunca dice si hubo sanción (RN-05).
- porqué: son los lugares donde el reportante ve al otro jugador hoy.
- descartado: por ahora, el chat del lobby (llegó después con D-159a). Desde el 2026-11-30 también se reporta desde la tarjeta de otro jugador, sin prueba adjunta (D-150a).
- dónde vive: `Bastion.Client.Screens.Reports` (`ReportDialogViewModel`, `ReportDialogView`), `RoomSeatCard`, `FriendActionsMenu`, `MatchPlayersPanel`; PR Arclyne/bastion#53, rama `report-player`, commit `8e03816` sobre main a29e21b (2026-11-30), sin fusionar.
