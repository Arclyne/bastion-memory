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

Revisión de enero, PR Arclyne/bastion#132, fusionado el 2027-01-02: si se pierde la respuesta, el juego pregunta en qué quedó la partida; la tarjeta espera medio segundo antes de aceptar un clic ([[D-394j-el-final-de-una-partida-siempre|D-394j]]); el botón cuenta desde la oferta ([[D-395j-el-boton-de-tablas-cuenta-desde|D-395j]]); el servidor comprueba si la oferta se guardó ([[D-396j-si-falla-el-guardado-del-final|D-396j]]) y cierra primero lo que ya había vencido ([[D-397j-antes-de-mover-pedir-tablas-o|D-397j]]). Lo que el documento dice distinto está en la T-279j.
