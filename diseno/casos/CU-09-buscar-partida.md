---
tipo: caso
id: CU-09
nombre: Elegir modo y buscar partida clasificatoria
prioridad: Must
categoria: Jugabilidad
estado: con código
decisiones: REQ D-01, REQ D-24, REQ D-29
verificado: 2026-11-30 (CU-09-buscar-partida.tex leído completo y código del PR Arclyne/bastion#54, fusionado en main f7aa741; sin probar en el juego, T-60a)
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

## Nota
Desde main f7aa741 (PR Arclyne/bastion#54) se puede elegir modo y reloj con la última elección recordada, la cola por modo y reloj con cuatro en el modo de cuatro, y el elo en los tres modos (D-147a, D-148a). Pasan las pruebas; falta probarlo en el juego (T-60a). Sin construir: ventana de elo (RN-03), aviso de búsqueda lenta (FA-06) y hoja rápida (FA-02).
