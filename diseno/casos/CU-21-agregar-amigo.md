---
tipo: caso
id: CU-21
nombre: Agregar a un amigo
prioridad: Must
categoria: Obligatorio
estado: con código
decisiones: ninguna
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-12-08 (Claude de José: nombres de tipos en main d5ef255, que compila y pasa las 2,372 pruebas)
---
# CU-21 · Agregar a un amigo
Fuente: `requisitos-bastion/casos/CU-21-agregar-amigo.tex` (no se copia).

## Código
- `IFriendshipService.SearchPlayers`
- `IFriendshipService.SendFriendRequest`
- `IFriendshipService.CancelFriendRequest`
- `Bastion.Contracts.Friends`
- `Bastion.Server.Host.Friends`
- `Bastion.Server.Application.Friends`
- `Bastion.Domain.Friends`
- `Bastion.Client.Networking.Friends`
- `Bastion.Client.Screens.MainMenu.Friends`
- `PlayerDirectory`

## Nota
Desde el PR Arclyne/bastion#85, la búsqueda por nombre y por código de amigo vive en `PlayerDirectory`; es un cambio de estructura, sin cambio de comportamiento declarado.
