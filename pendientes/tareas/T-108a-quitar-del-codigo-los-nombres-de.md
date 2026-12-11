---
tipo: tarea
id: T-108a
fecha: 2026-12-10
autor: angel
estado: pendiente
grupo: estandar
---
# T-108a · Quitar del código los nombres de dirección y las incoherencias de vocabulario
- hecho cuando: cada caso quedó con nombre del dominio (D-315a), una decisión por commit, compila con 0 avisos y pasan las pruebas. Visto en main 2026-12-10:
  - dirección (barrido completo de src en main 225cbcd, 2026-12-10; las pruebas repiten los nombres):
    - (hecho, D-319a) `…ThroughApplication` y `…ThroughService`.
    - (hecho, D-320a) `Receive…` de los ViewModels y la tecla Escape; `ReceiveNotification` quedó en D-325a.
    - (hecho, D-321a, PR #113) Eventos por llegada de red: `ChatMessageReceived`, `MatchChatMessageReceived`, `PrivateMessageReceived`, `RoomInvitationReceived`/`InvitationReceived`, `FriendRequestReceived` (con sus `…EventArgs`, `To…ReceivedEventArgs`, `ToReceivedMessage`) y `MatchPlayViewModel.MatchEndReceived`.
    - (hecho, D-322a, PR #112) `Send…` que el jugador no «envía»: `MatchPlayViewModel.SendMove`/`sentMoveNumber`/`isSent`, `MatchSearchViewModel.SendRequest`, `PrivateRoomViewModel.SendRoomRequest`, `MatchChatViewModel.SendToJoinedMatch`, `LoginCodeViewModel.SendCode`, `TwoFactorSettingsViewModel.SendPassword`/`sendCode`, `RegistrationViewModel.SendAnswers`.
    - (hecho, D-323a, PR #115) Lado de la red: `MatchPlayViewModel.TakeServerTurn`, `LoginTranslator.CleanClientText(receivedText)`, `ProfileService.ReportServerFailure`, `FriendsPanelViewModel.HandleRemoteFriendshipStarted`.
    - (hecho, D-324a a D-328a, PR #114 y #116) Otros: `NotificationOutbox` (`outbox`, `ReplaceOutbox`), `UploadPhoto` (`ProfilePhotoService`, `ProfileService`) y `ProfilePhotoViewModel.Upload`, `BastionGame.Forward…` (`ForwardBoardInput`, `ForwardWallKeys`, `ForwardWallCursor`, `ForwardBoardClick`), `FriendRequestsViewModel.ReportResponseFailure`, `DrawResponse`.
    - (hecho, D-329a, PR #117) Vistos al aplicar los grupos 4, 5 y 7: `ReportSendFailure` (3 métodos) pasa a `ReportSendMessageFailure`/`ReportSendRequestFailure`; `ServerFailureReason` se revisó y se queda (Claude, sin aprobar).
    - Dudosos: `SendKeepAlive`, `IChatBroadcaster.Broadcast`, `ClientConnection`/`ClientDevice`/`ClientVersion` (D-077a eligió `ClientDevice`), `ServerUnreachableException`/`ServerErrorException`.
  - vocabulario: `FindAccount` privado en 6 services y `IRoomRegistry.FindHostedRoom` no devuelven `Lookup` (serían `Get`/`Require`); `Outcome`/`Result` sin significado fijo (`FriendRequestOutcome` y `FriendRequestResult`; `HistoryOutcome` con `HistoryResult`); `ReportRequest` (D-077a; `DrawResponse` hecho en D-328a); `RoomKeeper` junto a `RoomRegistry` sin significado de «Keeper»; `ServiceFailureHandler` (Handler, aunque implementa `IErrorHandler`).
  - Relacionadas: Q-21a (`ToContract…`/`ToDomain…`, nombre de capa) y T-72a. D-106j cita «v2.6 §2.14.4», que el vault no tiene.
- bloqueada por: los grupos de dirección los pidió Angel y están en main e527f1b (PR #111 a #117); lo que queda (sin decidir, dudosos y vocabulario) no lo ha pedido, y cada renombre se decide caso por caso.
