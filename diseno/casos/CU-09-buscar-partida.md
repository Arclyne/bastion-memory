---
tipo: caso
id: CU-09
nombre: Elegir modo y buscar partida clasificatoria
prioridad: Must
categoria: Jugabilidad
estado: con código
decisiones: REQ D-01, REQ D-24, REQ D-29, D-147a, D-148a, D-156a, D-157a, D-158a, D-371j, D-372j, D-373j, D-374j, D-375j, D-376j, D-377j
verificado: 2026-11-30 (CU-09-buscar-partida.tex leído completo y código del PR Arclyne/bastion#54, fusionado en main f7aa741); 2026-11-30 noche (main b424d0b con los PR #58 y #61; mapa regenerado; probado en el juego en parte, T-69a y T-70a); 2026-12-10 (Claude de Angel: espacios de Application tras partirlo por subfunción, D-305a, en la rama `split-accounts-folder` sobre main 7d6e112, sin fusionar; compila y pasan Application.Tests y Host.Tests); 2027-01-01 (Claude de José: caso leído completo; rama del PR Arclyne/bastion#129, compilada, con sus pruebas y probada en el juego; main sigue sin esos cambios)
---
# CU-09 · Elegir modo y buscar partida clasificatoria
Fuente: `requisitos-bastion/casos/CU-09-buscar-partida.tex` (no se copia).

## Código
- `IMatchmakingService.StartSearch`
- `IMatchmakingService.CancelSearch`
- `IMatchmakingService.ConfirmPresence`
- `Bastion.Contracts.Matchmaking`
- `Bastion.Server.Host.Matchmaking`
- `Bastion.Server.Application.Matchmaking`
- `Bastion.Server.Application.Matchmaking.Search`
- `Bastion.Server.Application.Matchmaking.Pool`
- `Bastion.Server.Application.Matchmaking.Creation`
- `Bastion.Domain.Matchmaking`
- `Bastion.Server.Adapters.Matchmaking`
- `Bastion.Client.Networking.Matchmaking`
- `MatchSearchPanel`
- `MatchSearchViewModel`
- `MatchSearchStage`
- `PresenceDialogView`
- `SearchChoice`
- `SearchChoiceSheetView`
- `SearchChoiceSheetViewModel`
- `SearchChoiceStore`
- `RankedModes`
- `EloDuel`
- `MatchmakingPolicy`
- `MatchSearch`

## Nota
Desde main f7aa741 (PR Arclyne/bastion#54) se puede elegir modo y reloj con la última elección recordada, la cola por modo y reloj con cuatro en el modo de cuatro, y el elo en los tres modos (D-147a, D-148a). Probado en el juego el 2026-11-30 (T-60a); los detalles que salieron se corrigieron en el PR Arclyne/bastion#58 (D-156a, prueba en T-69a). La hoja rápida (FA-02) queda cubierta por esa hoja, sin pantalla completa de modos (D-157a). La ventana de elo (RN-03, D-158a) está en main por el PR Arclyne/bastion#61; dos cuentas cercanas se emparejaron al momento y falta ver que crece (T-70a). Sin construir: aviso de búsqueda lenta (FA-06) y volver a la cola con el tiempo acumulado (FA-07).

Revisión de enero, PR Arclyne/bastion#129, fusionado el 2027-01-02: Enter y los avisos (D-371j), cancelar espera al servidor (D-372j), gana la última búsqueda (D-373j), al volver la conexión se recupera la partida o se quita la búsqueda (D-374j), nadie pierde su lugar si la partida no se guarda (D-375j), un error no previsto no apaga el servidor (D-376j, falta Angel: Q-46j) y avisa a los tres minutos (D-377j, FA-06 en parte). La confirmación de FA-07 sigue sin construirse; el juego no la necesita (T-279j).
