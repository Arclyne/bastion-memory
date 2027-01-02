---
tipo: caso
id: CU-12
nombre: Expulsar a un jugador de la sala
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: REQ D-27, D-378j, D-381j, D-382j
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2027-01-01 (Claude de José: caso leído completo; rama del PR Arclyne/bastion#130, compilada, con sus pruebas y probada en el juego; main sigue sin esos cambios)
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

Revisión de enero, PR Arclyne/bastion#130, fusionado el 2027-01-02: expulsar espera al servidor (D-378j), la sala se vuelve a pedir si se pierde la respuesta (D-381j) y quien salió justo antes tampoco vuelve (D-382j). Falta el invitado que entra con otra cuenta (T-260j, Q-38j).
