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

## Nota
Revisión de enero, PR Arclyne/bastion#131, sin fusionar: el tablero no recibe clics ni teclas detrás de una ventana (D-387j), la sesión terminada lleva al inicio (D-388j), el juego pregunta al servidor si duda de una jugada (D-389j), el servidor comprueba si se guardó (D-390j), el turno de quien no tiene jugadas pasa solo (D-392j, falta Angel en la Q-30j) y la última jugada queda marcada (D-393j). Lo que el documento dice distinto está en la T-279j.
