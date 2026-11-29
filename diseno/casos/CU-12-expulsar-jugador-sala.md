---
tipo: caso
id: CU-12
nombre: Expulsar a un jugador de la sala
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-27
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego)
---
# CU-12 · Expulsar a un jugador de la sala
Fuente: `requisitos-bastion/casos/CU-12-expulsar-jugador-sala.tex` (no se copia).

## Código
- `IRoomService.KickPlayer`
- `KickPlayerDialogView`
- `WaitingRoom`
- `RoomRegistry`

## Nota
El PR Arclyne/bastion#40 (fusionado el 2026-11-19) agrega la operación y el diálogo; la sala ya rechazaba al expulsado (`HasKicked`). Sin bitácora de esa sesión.
