---
tipo: caso
id: CU-23
nombre: Invitar a un amigo a jugar
prioridad: Must
categoria: Obligatorio
estado: parcial
decisiones: REQ D-24, REQ D-29, D-128a
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a)
---
# CU-23 · Invitar a un amigo a jugar
Fuente: `requisitos-bastion/casos/CU-23-invitar-amigo-a-jugar.tex` (no se copia).

## Código
- `IRoomInvitationService.InviteFriend`
- `IRoomInvitationService.AcceptInvitation`
- `IRoomInvitationService.DeclineInvitation`
- `FriendInvitationService`
- `RoomInvitation`
- `RoomInvitationExpiryService`
- `RoomInvitationClient`
- `RoomInvitationViewModel`
- `RoomInvitationToast`
- `PrivateRoomViewModel`

Rama «match-history», PR Arclyne/bastion#49 (92c4c5b, abierto). Pasan las 1,850 pruebas; nadie abrió el juego (T-42a). Pendientes en T-41a; si la invitación se guarda en la base, en Q-19a.
