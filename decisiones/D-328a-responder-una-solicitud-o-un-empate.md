---
tipo: decision
id: D-328a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: estandar
---
# D-328a · Responder una solicitud o un empate es una respuesta Answer, no un Response
- sobre: D-077a, [[D-315a-los-nombres-del-codigo-no-dicen|D-315a]], T-108a (grupo 7 y vocabulario)
- Angel decidió (2026-12-10): aplicar el grupo 7 de T-108a («aplica todos los que falten»).
- Claude eligió (sin aprobar), con Fable como asesor:
  - `FriendRequestsViewModel.ReportResponseFailure` → `ReportAnswerFailure`; el parámetro `response` de `Respond` → `answer`; log «The friend request could not be answered.».
  - `DrawResponse` → `DrawAnswer` (Application, archivo `DrawAnswer.cs`), con el parámetro `answer` en `IMatchDrawService.RespondToDraw`, `MatchDrawService` y `MatchService` del Host; pruebas: `expectedAnswer`.
  - Encaja con lo que ya decía el cliente: `MatchDrawViewModel.AnswerDraw` y el texto `DrawAnswerFailed`.
- se quedan: `RespondToDraw` (contrato, Host, Application, cliente), `Respond` y el recurso `FriendsRespondFailed`: «responder» es verbo del jugador, y cambiarlos toca el contrato sin que lo pidan D-315a ni D-077a.
- descartado: `DrawOfferAnswer` (más largo; el dominio dice `AcceptDraw`/`RejectDraw`); `Resolve`/`ReportResolutionFailure` para las solicitudes (más exacto, porque `Respond` también cancela, pero amplía el alcance).
- dónde vive: rama `domain-names-board-input-draw-answer`, [PR 114](https://github.com/Arclyne/bastion/pull/114), fusionado en main 75a06e4 el 2026-12-10. Pruebas como en [[D-327a-la-entrada-del-tablero-se-aplica|D-327a]]. No se probó en el juego.
