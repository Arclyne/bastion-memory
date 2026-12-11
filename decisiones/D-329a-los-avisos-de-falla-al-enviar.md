---
tipo: decision
id: D-329a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: estandar
---
# D-329a · Los avisos de falla al enviar nombran lo que se envía y ServerFailureReason se queda
- sobre: [[D-315a-los-nombres-del-codigo-no-dicen|D-315a]], [[D-322a-las-pantallas-nombran-la-accion-del|D-322a]], T-108a (pendiente de los grupos 4, 5 y 7)
- Angel decidió (2026-12-10): renombrar los `ReportSendFailure` con complemento explícito: `ReportSendMessageFailure` en `MatchChatViewModel` y `ModeratedChatViewModel`, `ReportSendRequestFailure` en `AddFriendViewModel`. Eran 3 métodos privados y 9 llamadas, no unos 13.
- Claude propuso (con Fable) dejarlos, y no se adoptó: `Send` es acción del jugador que D-315a deja pasar (`SendInJoinedMatch`, `AddFriendViewModel.SendRequest`) y siguen la familia `Report<acción>Failure` (`ReportMoveFailure`, `ReportSearchFailure`, `ReportLoadFailure`…). `Send` se conserva en el nombre nuevo.
- descartado: `ReportMessageFailure`/`ReportFriendRequestFailure` (pierden el verbo; «MessageFailure» se lee como «mensaje de fallo» y `FriendRequestFailure` no distingue enviar de responder).
- Claude eligió (sin aprobar): dejar `ServerFailureReason` (8 constantes del Host). «Server» es el actor que falló, no una dirección: distingue «falló el servidor» de «se rechazó al jugador», como `ServerErrorException` del cliente; `Reason` es el término de `FaultException`. La de `ServiceFailureHandler` sigue pública porque la usan las pruebas (`TestServiceFailureHandler`).
- dónde vive: rama `rename-report-send-failure`, commit a67b3d0, [PR 117](https://github.com/Arclyne/bastion/pull/117), fusionado en main fe1ae49 el 2026-12-10.
- probado (2026-12-10): compila con el mismo aviso de main (IDE0200 en `LoginViewModel.cs`); pasan las 1940 pruebas de Client. No se probó en el juego.
