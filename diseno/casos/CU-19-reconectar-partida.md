---
tipo: caso
id: CU-19
nombre: Reconectar a una partida en curso
prioridad: Must
categoria: Jugabilidad
estado: con código
decisiones: REQ D-01
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2026-12-08 (Claude de José: espacios de nombres en main 5ce53f0, que separa el código de la partida en subcarpetas por el PR Arclyne/bastion#87; no se abrió el juego)
---
# CU-19 · Reconectar a una partida en curso
Fuente: `requisitos-bastion/casos/CU-19-reconectar-partida.tex` (no se copia).

## Código
- `IMatchService.FindOngoingMatch`
- `IMatchService.RejoinMatch`
- `MatchConnectionViewModel`
- `MatchConnectionPolicy`
- `Bastion.Server.Application.Matches.Connection`

## Nota
PR Arclyne/bastion#39 (fusionado el 2026-11-19), según D-093a: marca al desconectado, avisa a los rivales y lo deja volver con el estado completo (`RejoinMatch`). Sin bitácora de esa sesión.
