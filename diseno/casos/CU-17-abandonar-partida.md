---
tipo: caso
id: CU-17
nombre: Abandonar la partida
prioridad: Must
categoria: Jugabilidad
estado: con código
decisiones: D-278j, D-284j, D-285j, D-289j
verificado: 2026-11-13 (nombres de contratos y carpetas de Arclyne/bastion@6dfb198; el caso no se leyó completo ni se probó, T-06a); 2026-11-29 (Claude de Angel: nombres en Arclyne/bastion main b3b1275 y mapa regenerado desde ese commit; no se compiló, no se corrieron las pruebas ni se abrió el juego); 2026-12-08 (Claude de José: espacios de nombres en main 5ce53f0, que separa el código de la partida en subcarpetas por el PR Arclyne/bastion#87; no se abrió el juego); 2026-12-09 (Claude de José: la desconexión en la rama local `disconnection-outcome`, probada en el juego; requisitos de GitHub del 2026-11-29; main sin ese cambio); 2026-12-09 noche (Claude de José: la desconexión ya en main acf0f97, mapa regenerado desde ese commit)
---
# CU-17 · Abandonar la partida
Fuente: `requisitos-bastion/casos/CU-17-abandonar-partida.tex` (no se copia).

## Código
- `IMatchService.AbandonMatch`
- `Bastion.Server.Application.Matches.Abandonment`
- `MatchAbandonmentViewModel`
- `AbandonConfirmDialogView`
- `MatchEndDialogView`

## Nota
Desconexión (en main por el PR Arclyne/bastion#89, fusionado el 2026-12-09, T-96j, D-300j): perder la conexión ya no es abandono ([[D-278j-solo-la-conexion-perdida-se-libra|D-278j]]) y cerrar la ventana en plena partida, o en la cuenta regresiva antes del tablero, pide confirmar el abandono (D-284j, D-285j). Contradice el objetivo, el disparador, FA-06, FA-07, EX-02, POST-01, POST-02, RN-06 y RN-07; cambios propuestos en `bastion2.0/context/revision-desconexion/cambios-requisitos-sad.md` ([[D-289j-la-desconexion-sin-regreso-reemplaza-en|D-289j]]).

Revisión de enero, PR Arclyne/bastion#132, fusionado el 2027-01-02: la pregunta se cierra si la partida termina y se actualiza si sale otro ([[D-394j-el-final-de-una-partida-siempre|D-394j]]); el texto del elo que no se pudo calcular es nuevo ([[D-395j-el-boton-de-tablas-cuenta-desde|D-395j]]); el servidor comprueba si la salida se guardó ([[D-396j-si-falla-el-guardado-del-final|D-396j]]) y cierra primero lo que ya había vencido ([[D-397j-antes-de-mover-pedir-tablas-o|D-397j]]). Lo que el documento dice distinto está en la T-279j.
