---
tipo: caso
id: CU-16
nombre: Rendirse
prioridad: Should
categoria: Jugabilidad
estado: con código
decisiones: D-090a
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-29 (Claude de Angel: D-090a y main c040561)
---
# CU-16 · Rendirse
Fuente: `requisitos-bastion/casos/CU-16-rendirse.tex` (no se copia).

## Código
- `IMatchService.AbandonMatch`
- `AbandonConfirmDialogView`

## Nota
Angel decidió juntar Rendirse con abandonar (D-090a): la única salida voluntaria es «Salir de la partida» (CU-17) y se guarda como abandono. `MatchEndReason.Resignation` y los textos «Te rendiste» quedan sin uso. Falta marcar el caso fuera del alcance en `requisitos-bastion` (T-33a).
