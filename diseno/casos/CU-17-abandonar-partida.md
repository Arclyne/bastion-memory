---
tipo: caso
id: CU-17
nombre: Abandonar la partida
prioridad: Must
categoria: Jugabilidad
estado: con código
decisiones: ninguna
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2026-12-08 (Claude de José: espacios de nombres en main 5ce53f0, que separa el código de la partida en subcarpetas por el PR Arclyne/bastion#87; no se abrió el juego)
---
# CU-17 · Abandonar la partida
Fuente: `requisitos-bastion/casos/CU-17-abandonar-partida.tex` (no se copia).

## Código
- `IMatchService.AbandonMatch`
- `Bastion.Server.Application.Matches.Abandonment`
- `MatchAbandonmentViewModel`
- `AbandonConfirmDialogView`
- `MatchEndDialogView`
