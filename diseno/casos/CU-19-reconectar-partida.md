---
tipo: caso
id: CU-19
nombre: Reconectar a una partida en curso
prioridad: Must
categoria: Jugabilidad
estado: con código
decisiones: REQ D-01, D-094a, D-095a, D-287j, D-288j, D-289j
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2026-12-08 (Claude de José: espacios de nombres en main 5ce53f0, que separa el código de la partida en subcarpetas por el PR Arclyne/bastion#87; no se abrió el juego); 2026-12-09 (Claude de José: la desconexión en la rama local `disconnection-outcome`, probada en el juego; requisitos de GitHub del 2026-11-29; main sin ese cambio); 2026-12-09 noche (Claude de José: la desconexión ya en main acf0f97, mapa regenerado desde ese commit)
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

Desconexión (en main por el PR Arclyne/bastion#89, fusionado el 2026-12-09, T-96j, D-300j): al vencer `MatchConnectionPolicy.ReturnDelay` el servidor decide la partida sin elo con la regla de D-281j, también con los dos jugadores fuera (D-287j), y la tarjeta del rival solo dice «Reconectando...» ([[D-288j-la-tarjeta-de-espera-solo-dice|D-288j]]). Reemplaza en parte D-094a y D-095a. Contradice el paso 2, FA-01, FA-03, FA-06, RN-03 y la justificación del dato de conexión; cambios propuestos en `bastion2.0/context/revision-desconexion/cambios-requisitos-sad.md` (D-289j).

Revisión de enero, PR Arclyne/bastion#133, sin fusionar: el juego vuelve solo cada cinco segundos durante el primer minuto y no le quita la partida al equipo elegido ([[D-399j-el-juego-vuelve-solo-a-la|D-399j]]); «Conexión perdida» dice de quién es el turno y deja ir al menú ([[D-400j-conexion-perdida-dice-de-quien-es|D-400j]]); el servidor insiste en anotar la desconexión y en retomar las partidas ([[D-401j-el-servidor-insiste-en-anotar-quien|D-401j]]), y da la conexión por perdida a los 45 segundos de silencio ([[D-402j-una-senal-cada-15-segundos-y|D-402j]], falta Angel en la [[Q-33j-huecos-acortar-el-plazo-en-que|Q-33j]]); el resultado perdido sale al abrir el menú ([[D-403j-al-abrir-el-menu-se-ve|D-403j]]). Lo que el documento dice distinto está en la T-279j.
