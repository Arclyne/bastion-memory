---
tipo: caso
id: CU-18
nombre: Finalizar la partida
prioridad: Must
categoria: Jugabilidad
estado: parcial
decisiones: D-087a, D-117a, D-280j, D-281j, D-287j, D-289j
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2026-12-08 (Claude de José: espacios de nombres en main 5ce53f0, que separa el código de la partida en subcarpetas por el PR Arclyne/bastion#87; no se abrió el juego); 2026-12-09 (Claude de José: la desconexión en la rama local `disconnection-outcome`, probada en el juego; requisitos de GitHub del 2026-11-29; main sin ese cambio); 2026-12-09 noche (Claude de José: la desconexión ya en main acf0f97, mapa regenerado desde ese commit)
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

Desconexión (en main por el PR Arclyne/bastion#89, fusionado el 2026-12-09, T-96j, D-300j): forma de término nueva `Disconnection`, con `database/19_add_disconnection_end.sql` (D-280j); quien sale por desconexión no cambia su elo ni su `ModeStatistic`, y en cuatro jugadores el elo se reparte entre los que quedan (D-281j, [[D-287j-el-servidor-decide-la-conexion-perdida|D-287j]]). Contradice el paso 1, RN-01, RN-03, FA-03, POST-02 y POST-04; cambios propuestos en `bastion2.0/context/revision-desconexion/cambios-requisitos-sad.md` (D-289j).

Revisión de enero, PR Arclyne/bastion#132, fusionado el 2027-01-02: el resultado siempre se ve ([[D-394j-el-final-de-una-partida-siempre|D-394j]]), se guarda una sola vez ([[D-396j-si-falla-el-guardado-del-final|D-396j]]) y el tiempo de una falla del servidor no se cobra ([[D-398j-el-tiempo-de-una-falla-del|D-398j]] y [[D-410a-el-reloj-no-se-cobra-durante|D-410a]]). Lo que el documento dice distinto está en la T-279j.
