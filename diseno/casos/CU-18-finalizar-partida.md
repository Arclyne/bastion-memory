---
tipo: caso
id: CU-18
nombre: Finalizar la partida
prioridad: Must
categoria: Jugabilidad
estado: parcial
decisiones: D-087a, D-117a
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2026-12-08 (Claude de José: espacios de nombres en main 5ce53f0, que separa el código de la partida en subcarpetas por el PR Arclyne/bastion#87; no se abrió el juego)
---
# CU-18 · Finalizar la partida
Fuente: `requisitos-bastion/casos/CU-18-finalizar-partida.tex` (no se copia).

## Código
- `Match`
- `MatchStatus`
- `MatchEndReason`
- `Bastion.Server.Application.Matches.Closure`
- `Bastion.Server.Application.Matches.Clock`
- `MatchEndViewModel`
- `MatchEndDialogView`

## Nota
El PR Arclyne/bastion#38 (`match-closure`, fusionado el 2026-11-19) cierra la partida por meta, abandono y reloj de turno, y el cliente muestra `MatchEndDialogView`. Los reintentos de EX-01 no existen (requisitos leídos el 2026-11-29). Angel decidió quitar el pendiente de cierre y reintentar en memoria (D-117a): construido y probado en vivo en main (PR Arclyne/bastion#46, D-117a); cambio de requisitos pendiente en T-32a. Sin bitácora de esa sesión.
