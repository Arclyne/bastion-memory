---
tipo: decision
id: D-323a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: estandar
---
# D-323a · Los nombres del turno, el texto del dispositivo, la falla de fotos y el manejador de amistad salen del juego
- sobre: [[D-315a-los-nombres-del-codigo-no-dicen|D-315a]], [[D-319a-los-services-del-host-llaman-a|D-319a]], [[D-320a-las-pantallas-aplican-anuncian-agregan-o|D-320a]], T-108a (grupo 5)
- Angel decidió (2026-12-10): aplicar el grupo 5 de T-108a (el lado de la red en el nombre).
- Claude eligió (sin aprobar), con Fable como asesor:
  - `MatchPlayViewModel.TakeServerTurn` → `AdvanceTurn`: nunca retrocede, lleva la partida al turno que sigue.
  - `MatchPlayViewModel.SyncServerTurn` → `CatchUpTurn` (no venía en la lista): corre cuando la vista quedó atrasada (`NotYourTurnException`).
  - `LoginTranslator.CleanClientText(receivedText, …)` → `CleanDeviceText(deviceText, …)`: limpia la huella y la versión del dispositivo.
  - `ProfileService.ReportServerFailure` → `ReportPhotoFolderFailure`: solo corre al atrapar `ProfilePhotoFolderException`.
  - `FriendsPanelViewModel.HandleRemoteFriendshipStarted` → sobrecarga `HandleFriendshipStarted(object?, FriendshipStartedEventArgs)`, junto a la de los eventos propios del panel (§2.12.2: Handle + evento).
- descartado: `CorrectTurn`; `RemoveControlCharacters` (el método también recorta al máximo); `ReportProfileStorageFailure` (más vago); renombrar el evento a `FriendRequestAccepted` (tocaba unos 8 archivos, rompía el par con `FriendshipStartedNotification` y es inexacto en la solicitud cruzada). Si la sobrecarga molesta: renombrar los eventos locales de `AddFriendViewModel` y `FriendRequestsViewModel`.
- fuera de este cambio: las constantes `ServerFailureReason` de varios services del Host (texto del fault); pendiente en T-108a.
- dónde vive: rama `domain-names-network-side`, un commit por renombre, [PR 115](https://github.com/Arclyne/bastion/pull/115), fusionado en main e527f1b el 2026-12-10.
- probado (2026-12-10): compila sin avisos nuevos; pasan Domain 655, Application 824, Host 875, Client 1940, Adapters 28, Contracts 4 y Logging 11. Integración y persistencia sin correr (sin Docker en la nube). No se probó en el juego.
