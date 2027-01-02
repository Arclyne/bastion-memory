---
tipo: tarea
id: T-187j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-187j · Huecos 2: resincronizar la sala del cliente con el servidor
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/10-salas-red.md`, H1, H3 y H4); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable
- qué pasa: la pantalla de la sala solo se entera por la respuesta de su propia acción (el servidor no le manda a quien la origina su propio aviso), pinta lo último que llega sin comparar versiones, tira los avisos si cree que no está en una sala y solo pide la sala completa al abrir el menú. Así, si se pierde la respuesta de «Expulsar», «Listo» o «Cambiar ajustes», el anfitrión lee «Algo salió mal. Vuelve a intentarlo.» y sigue viendo al expulsado («Iniciar» dice «No todas las plazas están ocupadas y listas.»); un jugador puede leer «Listo. Espera a que {0} inicie la partida.» mientras el anfitrión lo ve no listo; y si se pierde la respuesta de retar, el amigo acepta y espera sin límite en una sala que el anfitrión no ve (reintentar da «Ya le enviaste un reto…» o «Tu amigo no puede aceptar retos en este momento.», y crear sala «Ya estás en una sala.»).
- qué piden los casos de uso: CU-12 EX-01 y CU-23 EX-03 (consultar la sala tras un tiempo agotado), CU-23 FA-05 (llevar al retador a su sala).
- propuesta (Claude eligió, sin aprobar): un número de versión en `RoomState` para descartar lo viejo, avisar también a quien origina, y pedir la sala completa tras un error o un tiempo agotado.
- código (desde `bastion/src/`): `Bastion.Server.Application/Rooms/RoomKeeper.cs:85-86, 101-102, 113-114, 175-176`; `RoomRegistry.cs:124-133, 237-241`; `Bastion.Contracts/Rooms/RoomState.cs`; `Bastion.Client/Screens/MainMenu/Rooms/PrivateRoomViewModel.cs:437-442, 598-606, 650-653, 675-679, 697-716, 865-878`.
- relacionado: [[T-134j-huecos-preguntar-por-la-sala-tras|T-134j]] (tiempo agotado en la sala), [[T-138j-huecos-aclarar-los-casos-menores-de|T-138j]], [[T-135j-huecos-dar-los-60-segundos-de|T-135j]].
- otra causa (segunda revisión, caso 41, confirmado por Fable, baja, muy raro): retar a un amigo abre la sala y luego invita; si el amigo entró a otra sala entre ambos pasos, la invitación falla y nadie cierra la sala recién abierta, así que el retador queda en una sala del servidor que su pantalla no muestra (`FriendInvitationService.cs:52-64`; `Bastion.Server.Host/Rooms/RoomInvitationService.cs:80-101`).
- avance (2027-01-01): resuelta en el PR Arclyne/bastion#130, abierto y sin fusionar ([[D-380j-salir-de-la-sala-espera-la|D-380j]], [[D-381j-tras-una-respuesta-perdida-el-juego|D-381j]] y [[D-384j-un-jugador-esta-en-una-sala|D-384j]]). Se borra cuando se fusione.
- hecho cuando: la sala que ve cada jugador coincide con la del servidor tras una respuesta perdida o avisos cruzados
- bloqueada por: nada
