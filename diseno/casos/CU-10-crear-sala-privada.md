---
tipo: caso
id: CU-10
nombre: Crear una sala privada
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-01, REQ D-24, REQ D-29, D-153a
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2026-12-10 (Claude de Angel: espacios tras partir el proyecto por subfunción, D-306a, en la rama `split-accounts-folder` sobre main 7d6e112, sin fusionar; compila y pasan las pruebas de Client, Domain, Contracts, Application y Host)
---
# CU-10 · Crear una sala privada
Fuente: `requisitos-bastion/casos/CU-10-crear-sala-privada.tex` (no se copia).

## Código
- `IRoomService.CreateRoom`
- `IRoomService.ChangeOptions`
- `IRoomService.StartMatch`
- `Bastion.Contracts.Rooms`
- `Bastion.Server.Host.Rooms`
- `Bastion.Server.Application.Rooms`
- `Bastion.Domain.Rooms`
- `Bastion.Server.Adapters.Rooms`
- `Bastion.Client.Networking.Rooms`
- `Bastion.Client.Screens.MainMenu.Rooms`
- `Bastion.Client.Screens.MainMenu.Rooms.Settings`

## Nota
La pantalla llegó con el PR Arclyne/bastion#40 (`private-rooms`, fusionado el 2026-11-19): `PrivateRoomPanel` y `RoomSettingsSheetView` en el menú principal. No hay bitácora de esa sesión, así que no consta qué se probó.
Si el anfitrión sale o lo saca una sanción y quedan jugadores, el anfitrión pasa al del asiento más bajo (`WaitingRoom.PassHostToNextMember`) y se retiran las invitaciones pendientes (D-153a, PR Arclyne/bastion#59, en main a295e34). Se vio en el juego el 2026-11-30; el botón sigue diciendo «Cerrar sala» (T-68a).
