---
tipo: decision
id: D-200a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-200a · El código sin usar se borra salvo lo que usa EF
- sobre: D-199a; grupos High «Type member is never used (private accessibility)» y «Auto-property accessor is never used (non-private accessibility)» del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-03):
  - Lo que usa EF se queda: 11 constructores privados sin parámetros de entidades y `DeletedRowCount.DeletedRows.set` (lo llena `SqlQuery`).
  - Lo muerto en el juego se borra con la línea que lo llena: `PlayerCardView.HeaderTextSpacing`, `OpponentConnectionEventArgs.OccurredAt`, `PrivateRoomInvitee.RemainingTime` (el asiento no muestra la cuenta regresiva; si algún día la muestra, vuelve) y `ConversationRowViewModel.IsFriend`.
  - Lo muerto en pruebas se borra: `TestMatchDrawViewModel._notificationClient` y lo que guardaban 5 fakes sin que ninguna prueba lo leyera (`FakeRegistrationService.LastForm` y `LastIdentifier`, `FakeAccountSettingsClient.LastCurrentPassword`, `FakeConversationClient.LastSentText`, `FakeFriendClient.AcceptedFriendCode`, `FakeRoomClient.ChangedOptions`).
- porqué: el código que nadie lee confunde y se mantiene sin razón; lo que escribe EF no es código muerto.
- descartado: dejar lo muerto por si se usa; escribir pruebas nuevas para lo que guardaban los fakes.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: PR Arclyne/bastion#74 (rama `qodana-full-high`), abierto el 2026-12-03.
