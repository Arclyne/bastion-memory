---
tipo: caso
id: CU-11
nombre: Unirse a una sala con código
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-01, REQ D-24, REQ D-29
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego)
---
# CU-11 · Unirse a una sala con código
Fuente: `requisitos-bastion/casos/CU-11-unirse-sala-con-codigo.tex` (no se copia).

## Código
- `IRoomService.JoinRoom`
- `IRoomService.SetReady`
- `IRoomService.LeaveRoom`
- `JoinRoomDialogView`

## Nota
Pantalla del PR Arclyne/bastion#40 (fusionado el 2026-11-19), igual que CU-10: unirse con el código en `JoinRoomDialogView`. Sin bitácora de esa sesión.
