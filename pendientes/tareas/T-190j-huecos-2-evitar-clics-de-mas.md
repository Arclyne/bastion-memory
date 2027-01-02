---
tipo: tarea
id: T-190j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-190j · Huecos 2: evitar clics de más y salidas sin confirmar en salas y retos
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/11-salas-repeticiones.md`, H3, H4, H5 y N3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable
- qué pasa: mientras se envía expulsar, abrir sala o entrar con código, solo se bloquea el botón de enviar; «Cancelar» y Escape cierran el diálogo, pero la acción se aplica igual (el expulsado queda vetado sin que el anfitrión lea nada; la sala aparece aunque el jugador canceló). Con dos retos vivos, «Rechazar» con doble clic rechaza sin verlo el segundo, que se pinta en el mismo aviso. «Aceptar» del aviso de reto se solapa unos 20 px con «Salir de la sala», que no pide confirmación (falta una captura para el solape vertical). «Cerrar sala» del anfitrión tampoco confirma; con más jugadores no saca a nadie: solo sale el anfitrión y la sala pasa al siguiente (corregido por el caso 18; el texto del botón es T-68a).
- qué piden los casos de uso: CU-12 FA-01 (cancelar no envía nada), CU-10 (cerrar sala), CU-23.
- propuesta (Claude eligió, sin aprobar): bloquear «Cancelar» y Escape mientras se envía (o mostrar el resultado aunque se haya cerrado), pausar el aviso de reto un momento antes de pintar el siguiente, y pedir confirmación para «Salir de la sala» y «Cerrar sala».
- código (desde `bastion/src/Bastion.Client/Screens/MainMenu/`): `Rooms/KickPlayerDialogView.cs:35-38`; `Rooms/Settings/RoomSettingsSheetView.cs:187-194` y `RoomSettingsSheetViewModel.cs:210-214`; `Rooms/JoinRoomDialogView.cs:97-105` y `JoinRoomDialogViewModel.cs:85`; `Rooms/Invitations/RoomInvitationViewModel.cs:154-194, 215-241`; `RoomInvitationToast.cs:13-22, 76-98`; `Rooms/PrivateRoomPanel.cs:15-26, 174-190`; `Rooms/PrivateRoomViewModel.cs:245, 525-533`.
- relacionado: «que cerrar un diálogo de la partida no mueva el peón» (resuelta en el PR #131) (el mismo patrón en la partida).
- avance (2027-01-01): resuelto en parte en el PR Arclyne/bastion#130, fusionado el 2027-01-02. «Cancelar» y Escape se apagan mientras se envía, y el reto siguiente espera medio segundo ([[D-378j-en-las-salas-enter-contesta-y|D-378j]]). Falta decidir si «Salir de la sala» y «Cerrar sala» piden confirmación.
- hecho cuando: ninguna acción de sala se aplica tras «Cancelar» sin decirlo, y salir o cerrar la sala pide confirmación; comprobado con una captura del aviso de reto
- bloqueada por: nada
