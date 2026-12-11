---
tipo: decision
id: D-322a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: estandar
---
# D-322a · Las pantallas nombran la acción del jugador en vez de enviarla
- sobre: [[D-315a-los-nombres-del-codigo-no-dicen|D-315a]], D-077a, T-108a (grupo 4)
- Angel decidió (2026-12-10): aplicar el grupo 4 de T-108a («aplica todos los que falten»): quitar los `Send…` de cosas que el jugador no «envía».
- Claude eligió (sin aprobar), con Fable como asesor, por lo que hace cada método:
  - `MatchPlayViewModel.SendMove` → `MovePawn` (pareja de `PlaceWall` y de `IMatchesClient.MovePawn`); local `isSent` → `isSubmitted`, como `TrySubmitTurn`.
  - `MatchSearchViewModel.SendRequest` → `RunSearchStep(searchStep, stepName)`; `LogRequestFailure` → `LogSearchFailure`; en el log `Operation=` → `Step=`.
  - `PrivateRoomViewModel.SendRoomRequest` → `ChangeRoom(roomChange, reportError)`; `CreateSheetRequest` → `CreateSheetChange`; locales `answer` → `changedRoom`. No `Find…`: es un comando con efecto.
  - `MatchChatViewModel.SendToJoinedMatch` → `SendInJoinedMatch` (como `PlaceInJoinedMatch`/`MoveInJoinedMatch`).
  - `LoginCodeViewModel.SendCode` → `SubmitCode` (como `EmailVerificationViewModel.SubmitCode`).
  - `TwoFactorSettingsViewModel.SendPassword`/`SendCode` → `SubmitPassword`/`SubmitCode`.
  - `RegistrationViewModel.SendAnswers` → `SubmitAnswers` (sigue `CollectAnswers`).
- descartado: `PlayMove` («move» abarca peón y muro en `NextMoveNumber`); `StartChange`/`CompleteChange` (se confunden con `BeginChange`/`FinishChange`); `RegisterAccount` (casi sinónimo de `CreateAccount`).
- se queda: `AddFriendViewModel.SendRequest` («enviar solicitud de amistad» es acción del jugador).
- fuera de este cambio: `IsSending`, los textos de log que dicen «request» y unos 13 `ReportSendFailure` de los ViewModels (los notó Fable en el grupo 7).
- dónde vive: rama `domain-names-player-actions`, [PR 112](https://github.com/Arclyne/bastion/pull/112), fusionado en main 1a728e3 el 2026-12-10.
- probado (2026-12-10): compila sin avisos nuevos y pasan las 1940 pruebas de Client. No se probó en el juego.
