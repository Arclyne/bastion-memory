---
tipo: tarea
id: T-193j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-193j · Huecos 2: que retar a un amigo no deje una sala invisible
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/12-busqueda-salas-concurrencia.md`, H4; antes en T-188j como baja); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, muy raro
- qué pasa: retar sin tener sala revisa al amigo, abre la sala (con 3 o 4 consultas a la base en medio) y después invita. Si en ese rato el amigo entra a cualquier sala, el reto se rechaza con «Tu amigo no puede aceptar retos en este momento.» y el retador queda de anfitrión de una sala que no ve: crear da «Ya estás en una sala.» y buscar «Sal de tu sala privada antes de buscar partida.». Con un reto mutuo, los dos quedan así. Salidas que no se ven: retar otra vez (muestra la sala) o volver a entrar al menú.
- qué pide el caso de uso: CU-23 FA-04 («sin crear la sala»).
- propuesta (Claude eligió, sin aprobar): reservar al amigo antes de abrir la sala, o cerrar la sala si el reto se rechaza.
- código (desde `bastion/src/`): `Bastion.Server.Application/Rooms/Invitations/FriendInvitationService.cs:52-64`; `RoomKeeper.cs:47-58`; `RoomRegistry.cs:243-246`.
- avance (2027-01-01): resuelta en el PR Arclyne/bastion#130, abierto y sin fusionar ([[D-384j-un-jugador-esta-en-una-sala|D-384j]]). Se borra cuando se fusione.
- hecho cuando: un reto rechazado nunca deja al retador en una sala que no ve
- bloqueada por: nada
