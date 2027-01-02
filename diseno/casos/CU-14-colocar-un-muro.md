---
tipo: caso
id: CU-14
nombre: Colocar un muro
prioridad: Must
categoria: Jugabilidad
estado: con código
decisiones: ninguna
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-12-08 (Claude de José: espacios de nombres en main 5ce53f0, que separa el código de la partida en subcarpetas por el PR Arclyne/bastion#87; no se abrió el juego)
---
# CU-14 · Colocar un muro
Fuente: `requisitos-bastion/casos/CU-14-colocar-un-muro.tex` (no se copia).

## Código
- `IMatchService.PlaceWall`
- `WallPolicy`
- `Bastion.Server.Application.Matches.Moves`

## Nota
Revisión de enero, PR Arclyne/bastion#131, sin fusionar: un muro enviado no se puede cambiar (D-387j), el juego pregunta al servidor si duda de una jugada (D-389j), el servidor comprueba si se guardó (D-390j), el turno de quien no tiene jugadas pasa solo (D-392j, falta Angel en la Q-30j) y el muro nuevo queda resaltado (D-393j). Lo que el documento dice distinto está en la T-279j.
