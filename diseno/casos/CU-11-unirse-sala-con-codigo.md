---
tipo: caso
id: CU-11
nombre: Unirse a una sala con código
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-01, REQ D-24, REQ D-29, D-378j, D-381j, D-382j, D-384j
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2027-01-01 (Claude de José: caso leído completo; rama del PR Arclyne/bastion#130, compilada, con sus pruebas y probada en el juego; main sigue sin esos cambios)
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

Revisión de enero, PR Arclyne/bastion#130, fusionado el 2027-01-02: el código se encuentra dentro del texto pegado (D-378j), la sala aparece aunque se pierda la respuesta (D-381j), el código de una partida empezada no cuenta como equivocado (D-382j) y entrar no deja al jugador también en la cola (D-384j).
