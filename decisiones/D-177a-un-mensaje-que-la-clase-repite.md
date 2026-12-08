---
tipo: decision
id: D-177a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-177a · Un mensaje que la clase repite va en una constante privada
- sobre: E-47, E-79, 1.3.1
- Angel decidió (2026-12-04):
  - Un mensaje de excepción o de bitácora que se usa una sola vez se escribe en el `throw` o en la llamada.
  - Si la misma clase lo repite, va en una constante privada de esa clase (como `TwoFactorService.ServerFailureReason` y el `DefaultMessage` de las excepciones propias).
  - Un texto igual en clases distintas no se comparte: cada uno describe su propio `switch` o caso, y una constante común las acoplaría por una frase (E-47: mismo valor con distinto significado no es duplicación).
- porqué: duda de Angel al revisar los textos traducibles. Se encontraron 6 clases que repetían su propio mensaje.
- Claude eligió (sin aprobar): nombres con sufijo `Message`: `Match.PlacementsTakenMessage`, `MatchEndText.UnsupportedEndReasonMessage`, `RoomSettingsSheetViewModel.UnsupportedPurposeMessage`, `PrivateRoomModes.UnsupportedModeMessage`, `NoticeBox.UnsupportedToneMessage`, `IconCatalog.IconsNotLoadedMessage`, cada una al final de las constantes privadas de su clase.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: rama `qodana-review-fixes`, PR #70.
