---
tipo: caso
id: CU-13
nombre: Mover el peón
prioridad: Must
categoria: Jugabilidad
estado: con código
decisiones: ninguna
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-12-08 (Claude de José: espacios de nombres en main 5ce53f0, que separa el código de la partida en subcarpetas por el PR Arclyne/bastion#87; no se abrió el juego); 2026-12-10 (Claude de Angel: espacios tras partir el proyecto por subfunción, D-306a, en la rama `split-accounts-folder` sobre main 7d6e112, sin fusionar; compila y pasan las pruebas de Client, Domain, Contracts, Application y Host)
---
# CU-13 · Mover el peón
Fuente: `requisitos-bastion/casos/CU-13-mover-el-peon.tex` (no se copia).

## Código
- `IMatchService.MovePawn`
- `PawnMovePolicy`
- `Bastion.Contracts.Matches`
- `Bastion.Server.Host.Matches`
- `Bastion.Server.Application.Matches`
- `Bastion.Server.Application.Matches.Moves`
- `Bastion.Domain.Matches`
- `Bastion.Domain.Matches.Boards`
- `Bastion.Domain.Matches.Moves`
- `Bastion.Client.Networking.Matches`
- `Bastion.Client.Networking.Matches.Moves`
- `Bastion.Client.Screens.Matches`
- `Bastion.Client.Screens.Matches.Scene`
