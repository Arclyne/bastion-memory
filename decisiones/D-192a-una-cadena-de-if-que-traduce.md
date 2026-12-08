---
tipo: decision
id: D-192a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-192a · Una cadena de if que traduce un valor pasa a switch
- sobre: 4.3.2, E-45, 2.10.1, E-22, D-181a
- Angel decidió (2026-12-04): de las 4 notas «Convert 'if' statement into 'switch'» del PR #69, pasan a switch expression `AccountContractTranslator.ToServiceCallException` (8 tipos de falla), `MatchConnectionViewModel.DescribeReturn` y la parte de `MatchDrawViewModel.DescribeOfferButton` que mira `MovesLeft` (`IsOwnOfferPending` queda como guarda). `PrivateRoomViewModel.DescribeHostWait` se queda con `if`, porque cada uno pregunta por algo distinto. La sugerencia sigue encendida.
- Angel señaló que los 0 y 1 eran números mágicos (E-22), y ya lo eran antes del cambio. Se nombraron `NoMissedMoves` y `OneMissedMove`, y `NoMovesLeft` y `OneMoveLeft`, que también usan `CanOfferDraw` y el descuento de jugadas.
- porqué: cada rama solo convierte un valor en otro (4.3.2). Cada valor válido tiene su rama: un conteo negativo de jugadas perdidas lanza `ArgumentOutOfRangeException`. En `MovesLeft`, las ramas `<= NoMovesLeft`, `OneMoveLeft` y `> OneMoveLeft` cubren todo, así que no hace falta `_`.
- descartado: convertir también `DescribeHostWait` (con `switch` sobre tupla o `true`); no convertir ninguno.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: rama `qodana-remaining-notes`, commit 3347713, PR #73.
- ampliada (2026-12-04): Angel aplicó el mismo criterio a las 14 notas «Convert 'if' statement into 'switch'» del análisis completo de Qodana (main 1ada119). Pasan a switch expression los `ToServiceCallException` privados de `ChatClient`, `ConversationClient`, `MatchClient`, `RegistrationClient` y `RoomInvitationClient`, `LockoutPolicy.GetLockDuration` y `SettingsViewModel.FormatPasswordChanged` (los dos con el mismo resultado que antes para cualquier número). Las ramas que armaban variables pasan a métodos privados `To…Exception` en el mismo cliente. **Claude eligió (sin aprobar)** dejarlos en el cliente y no en el traductor, como se había propuesto, porque los `ToRejection` del traductor tienen pruebas propias y así no se agregan métodos públicos. Se quedan con `if` y entran a la línea base: `LastSeenText` (cada `if` mira una propiedad distinta), `DescribeHostWait`, `PlayerCardView`, `JoinRoomDialogView`, `Match`, `ModeStatistic` y `LoginService` (ejecutan acciones). Commit 56eab88 en la rama `qodana-full-moderate`; compila con 0 avisos y pasan las 2317 pruebas; no se abrió el juego.
