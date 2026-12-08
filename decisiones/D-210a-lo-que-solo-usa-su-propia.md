---
tipo: decision
id: D-210a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-210a · Lo que solo usa su propia clase se vuelve privado
- sobre: E-10, E-16, E-56, R-47 (D-061j), D-200a; grupo Moderate «Member can be made private (non-private accessibility)» del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-04): los 48 miembros públicos que solo usa su propia clase se vuelven privados (dos de los 50 ya se habían borrado por D-200a):
  - 19 constantes del juego (políticas del dominio como `AgePolicy`, `PasswordPolicy`, `EloPolicy`, y tiempos de view models) y 9 de fábricas de muestras de pruebas; cada una pasa al bloque de constantes privadas;
  - los constructores de `PrivateMessageRowView`, `MatchHistoryRowView`, `FriendRelationshipResolver` y `RoomSnapshot`, que solo se crean desde su fábrica, y `RoomSnapshot.Invitations` con `private init`;
  - `MatchContractTranslator.ToPlayerStandings` y `ToStandingResult`, `RoomInvitationViewModel.ReceiveInvitation` y `EndInvitation`, movidos detrás del miembro que los llama;
  - las propiedades sin binding `PrivateRoomViewModel.HostNickname`, los dos `ClockMinutes`, `SearchChoiceSheetViewModel.Mode`, `TwoFactorSettingsViewModel.HasNotice` y `RegistrationViewModel.StepNumber` (pierden el `[DependsOn]` cuando nadie las enlaza);
  - las duraciones de `StrikePolicy` pasan a `_firstStrikeDuration` y `_secondStrikeDuration` (E-16).
- Claude eligió (sin aprobar): en los fakes, `FakeChatClient` guarda la hora en un campo `_confirmedSentAt` (E-10); `FakeNotificationClient` pierde el contador de desconexiones que nadie leía; `FakeProfileClient` devuelve `DefaultPhotoId` en lugar de una propiedad que siempre valía eso. Se aplicó la misma letra a pruebas y juego porque Angel contestó una sola «A».
- porqué: cada clase muestra solo lo que de verdad ofrece (la guía de .NET pide la menor visibilidad posible).
- descartado: dejar públicas las constantes de las políticas del dominio por si el cliente las usa; dejarlos en la línea base.
- código: compila con 0 avisos y pasan las 2,317 pruebas. Sin probar en el juego las pantallas cuyas propiedades cambiaron (sala privada, elección de búsqueda, pasos del registro, aviso del segundo factor).
- dónde vive: rama `qodana-full-moderate`, sin PR todavía.
