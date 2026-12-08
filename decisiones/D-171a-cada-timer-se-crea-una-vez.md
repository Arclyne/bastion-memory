---
tipo: decision
id: D-171a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: cliente
---
# D-171a · Cada timer se crea una vez y se reprograma con Change
- sobre: D-168a, 9.5.1
- Angel decidió (2026-12-03): un view model crea cada `ITimer` una sola vez, en el constructor (apagado con `Timeout.InfiniteTimeSpan`, o andando si arranca con la pantalla), lo guarda en un campo `readonly`, lo arranca o lo para con `Change` y lo desecha en `Dispose`. Ya no se destruye y se crea un timer nuevo cada vez.
- porqué: CA2213 marcaba 15 timers como no desechados. Sí se desechaban, pero con `Interlocked.Exchange(ref _timer, null)?.Dispose()`, que el analizador no reconoce. Ese truco estaba copiado 22 veces en 10 archivos, porque cada arranque tiraba el timer y creaba otro. `ITimer.Change` ya reprograma o pausa el timer y es seguro entre hilos, así que no hace falta recrearlo ni usar `Interlocked`. El estado que antes se leía de «el timer es null» queda en una bandera con nombre (`_isCountingDown`, `_isWaitingForMoveNotification`, `_isKeepingAlive`).
- Claude eligió (sin aprobar): `NotificationClient` guarda `Interlocked.Exchange` sobre `_isKeepingAlive`, porque el canal caído y el keep-alive pueden avisar a la vez desde dos hilos y `Disconnected` debe salir una sola vez. `ManualTimeProvider` de las pruebas ahora respeta `Change` (un timer apagado no dispara y no cuenta como activo). Arrancar un timer periódico que ya andaba reinicia su fase (sala privada, rival ausente); no cambia lo que se ve.
- descartado: suprimir CA2213 (Microsoft lo permite cuando el `Dispose` está más abajo); una clase propia `RestartableTimer` (la propuso Claude primero; `Change` ya hace lo mismo sin clase nueva).
- código: `MatchDrawViewModel`, `PrivateRoomViewModel`, `JoinRoomDialogViewModel`, `MainMenuViewModel`, `MatchConnectionViewModel`, `MatchSearchViewModel`, `RoomInvitationViewModel`, `VersusViewModel`, `MatchPlayViewModel`, `NotificationClient` y `ManualTimeProvider`. Compila sin errores, quedan 13 avisos (CA2213 9, CA1001 2, IDE0017 2) y pasan las 2,317 pruebas. No se abrió el juego.
- dónde vive: rama local `qodana-recommended-profile`, sin commit.
