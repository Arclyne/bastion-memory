---
tipo: decision
id: D-208a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-208a · Los miembros públicos que nadie lee se borran
- sobre: D-200a; subgrupo 3c del grupo Moderate «Type member is never used (non-private accessibility)» del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-03): se borran 8 miembros públicos que nadie lee:
  - `RoomModeOptionViewModel.IsIdle` e `IsCrowded` y `RoomInvitationViewModel.PendingCount` (ninguna vista los enlaza; `OptionCardFactory` solo enlaza `IsAvailable`, `IsSelected` y `CaptionText`);
  - `FoundOngoingMatch.IsFound` (el menú revisa `Match is null`, que sí le dice al compilador que no es null) y `EditableProfile.HasPhoto` (se usa la de `ProfileOwner`);
  - `Board.Walls` del dominio (el campo `_walls` se queda, lo usa la validación de muros);
  - la constante DefaultGameModeCode de `MatchmakingPolicy` (el cliente usa `RankedGameMode.Classic` con `DefaultClockMinutes`);
  - `FakeMatchClient.HasMatchEndedSubscribers` (ninguna prueba lo llama).
- porqué: igual que D-200a, el código que nadie lee confunde y se mantiene sin razón.
- descartado: dejar `Board.Walls` como vista pública del tablero.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: rama `qodana-full-moderate`, sin PR todavía.
