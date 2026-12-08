---
tipo: caso
id: CU-15
nombre: Ofrecer y aceptar tablas
prioridad: Should
categoria: Jugabilidad
estado: con código
decisiones: ninguna
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2026-12-08 (Claude de José: espacios de nombres en main 5ce53f0, que separa el código de la partida en subcarpetas por el PR Arclyne/bastion#87; no se abrió el juego)
---
# CU-15 · Ofrecer y aceptar tablas
Fuente: `requisitos-bastion/casos/CU-15-ofrecer-aceptar-tablas.tex` (no se copia).

## Código
- `IMatchService.OfferDraw`
- `IMatchService.RespondToDraw`
- `MatchDrawService`
- `Bastion.Server.Application.Matches.Draws`
- `MatchDrawViewModel`

## Nota
PR Arclyne/bastion#39 (`match-reconnection-and-draws`, fusionado el 2026-11-19). Usa la tabla DrawOffer. Sin bitácora de esa sesión.
