---
tipo: decision
id: D-320a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: estandar
---
# D-320a · Las pantallas aplican, anuncian, agregan o cierran lo que llega en vez de recibirlo
- sobre: [[D-315a-los-nombres-del-codigo-no-dicen|D-315a]], T-108a (grupo 2)
- Angel decidió (2026-12-10): quitar los `Receive…` del cliente («sí, haz el 2»), porque solo decían que el dato había llegado.
- Claude eligió (sin aprobar) los nombres, por lo que hace cada método en la pantalla:
  - `MatchPlayViewModel`: `ApplyPawnMove`, `ApplyWallPlacement`, `ApplyParticipationEnd`, `ApplyMatchEnd`. `MatchAbandonmentViewModel.AnnounceDeparture` (el mismo verbo que `IMatchCloser.AnnounceDeparture`).
  - `MatchDrawViewModel`: `ApplyOfferRefusal`, `CloseRejectedOffer`, `CloseExpiredOffer`.
  - `RoomInvitationViewModel.AddInvitation`, `ChatTabViewModel.AddPrivateMessage`, `PrivateConversationViewModel.AddPartnerMessage` (antes `Receive`), `LobbyChatViewModel.AddNewMessage`, `FriendsPanelViewModel.AddFriendRequest`, `FriendRequestsViewModel.AddReceivedRequest` («recibidas» es la pestaña del juego).
  - La tecla Escape: `IEscapeKeyReceiver.ReceiveEscapeKey` → `IDismissibleScreen.DismissTopmost` (cierra lo que esté encima: diálogo, panel o confirmación).
  - Pruebas: `InviteByHost` y `PostMessagesUpToMaximum`. Las variables de las lambdas siguen al método (`applyPawnMove`).
- fuera de este cambio: `INotificationCallback.ReceiveNotification` es una operación del contrato; va con el grupo de notificaciones de T-108a.
- dónde vive: rama local `domain-names-host-calls` en el Mac, rebasada sobre main 59e9a42 (PR #110): fbddf0d sobre 539b18a (D-319a), subida con el [PR 111](https://github.com/Arclyne/bastion/pull/111) (2026-12-10), fusionado en main ef9854d el mismo día. Compila sin avisos nuevos y pasan Domain 655, Application 824, Host 875, Client 1940 e Integration 3. No se probó en el juego.
