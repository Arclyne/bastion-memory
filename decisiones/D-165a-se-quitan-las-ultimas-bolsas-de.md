---
tipo: decision
id: D-165a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: revision
reglas: E-07
---
# D-165a · Se quitan las últimas bolsas de datos y de servicios
- sobre: D-161a, D-163a, D-164a
- Angel decidió (2026-12-03): tras una última búsqueda en todo el juego se quitan tres clases que existían solo por el límite de 3 parámetros. `PlayerActivity` (fachada que solo reenviaba a `IMatchmakingNotifier`, `IMatchmakingQueue` e `IRoomRegistry`): `RoomPlayerVerifier` recibe los tres servicios y `MatchmakingPlayerVerifier` solo los dos que usa. `SessionTicket`: `Session` recibe cuenta, hash del token, hora de emisión y conexión. `VerificationTicket`: `VerificationCode` recibe sus cinco datos y valida él mismo que el código venza después de emitirse. Después Angel pidió lo mismo para las pantallas: `MainMenuViewModel` pierde sus seis ViewModels hijos `required` y recibe en su constructor solo los dos que usa (`LeaderboardViewModel` y `MatchHistoryViewModel`, que recarga al reconectar); `MainMenuView` recibe directo los seis paneles que dibuja. `JoinedMatchViewModelSet` se queda, porque `Navigator` lo guarda y lo reusa al volver a la partida, al reincorporarse y al liberar, pero sus tres `required` (`Connection`, `Draw` y `ReportDialog`) pasan a su constructor, que queda con 6.
- porqué: igual que D-163a y D-164a, eran bolsas que el constructor desarmaba campo por campo, o una fachada sin lógica propia. `MainMenuViewModel` cargaba cuatro hijos (`PrivateRoom`, `Settings`, `PlayerCard` y `ReportDialog`) que nunca usaba, solo para que `MainMenuView` los sacara y se quedara en 3 parámetros. Una propiedad `required` obliga a darle valor al crear el objeto, así que funcionaba como un parámetro más del constructor puesto fuera de los paréntesis.
- Claude eligió (sin aprobar): se conservan `MoveTiming`, `RoomOpening` (alimenta el método estático `Room.Open`, donde el límite sigue), `HistoryLineup`, `MatchPeriod`, `RoomIdentity`, `ConversationPartner`, `SharedStandings` y `PrivateChatRoom`, porque se guardan como propiedad, los leen otros o tienen estado propio.
- descartado: quitar `NewPlayerAccount` (Angel eligió dejarlo): `Account` quedaría con 7 parámetros, cuatro de ellos `string` seguidos (apodo, correo, idioma y código de amigo), y un cruce compilaría sin aviso. Con la clase cada valor va con su nombre.
- dónde vive: PR Arclyne/bastion#66 (rama `remove-remaining-bags`), fusionado en main 5c4e510 el 2026-12-03; también probado en el Mac. Compila sin errores ni advertencias de código; pasan las 2,313 pruebas (533 de dominio, 775 de servidor y 1,005 de cliente). No se abrió el juego.
