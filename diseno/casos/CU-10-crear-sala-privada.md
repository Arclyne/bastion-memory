---
tipo: caso
id: CU-10
nombre: Crear una sala privada
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-01, REQ D-24, REQ D-29
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego)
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

## Nota
La pantalla llegó con el PR Arclyne/bastion#40 (`private-rooms`, fusionado el 2026-11-19): `PrivateRoomPanel` y `RoomSettingsSheetView` en el menú principal. No hay bitácora de esa sesión, así que no consta qué se probó.
