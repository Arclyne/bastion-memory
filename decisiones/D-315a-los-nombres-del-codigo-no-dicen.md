---
tipo: decision
id: D-315a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: estandar
---
# D-315a · Los nombres del código no dicen dirección y cada verbo y sufijo tiene un solo significado
- sobre: §2.2.1, §2.14.2, E-02, D-073a, D-075a, D-077a
- Angel decidió (2026-12-10): ningún nombre de método, clase, evento, campo o variable dice dirección (por dónde o hacia dónde viaja el dato): todos son del dominio. Amplía la prohibición de §2.2.1 (`SendToServer`, `ToClient`, `FromServer`) a `…Through…`, `Receive…`/`…Received` por llegada de red, `Send…` de algo que el jugador no "envía", `Outbox`/`Inbox`, `Upload`/`Download`, `Server`/`Response` dentro de un nombre. Un verbo vale si el jugador lo diría («enviar mensaje», «enviar solicitud de amistad»). Pidió dejar el vocabulario solo en el vault, no en el estándar.
- porqué: lenguaje ubicuo (Evans, *Domain-Driven Design*, 2003); el nombre habla del problema, no de la solución (McConnell, 2004, cap. 11); nombres que revelan intención y una palabra por concepto (Martin, 2008, cap. 2).
- Claude eligió (sin aprobar), sacado del código de main y de las decisiones citadas:
  - Verbos: `Find` = puede faltar, devuelve `Lookup<T>` (`IRoomKeeper.FindRoomOf`); `Get` = siempre existe o se calcula (`FriendRequest.GetExpirationTime`, D-031j); `Require` = valida y lanza; `Try` = bool sin lanzar (`ChatRateLimiter.TryAllowMessage`); `Is/Are/Has/Can/Should` y `Verify` (§2.2.3); `List` = varios o por página; `Load` = trae datos a una pantalla; `Show/Hide`; `Describe` = texto para el jugador; `Create` = objeto nuevo; `To<Tipo>/From<Tipo>` solo conversión; `Handle<Evento>`/`On<Evento>` (§2.12.2).
  - Sufijos: `Service`, `Repository` (base desde el servidor) / `Store` (datos locales del cliente, D-049j), `Client`, `View`/`ViewModel`, `Policy` (reglas puras del juego), `Translator` (entre capas), `Notifier`, `Registry` (lo vivo en memoria), `Catalog`, `Snapshot`, `Status` (D-073a), `Factory` solo con reglas propias (§2.4.3). Rechazo: `ChatRejection` → `ChatRejectionReason` → `ChatMessageRejectedFault` → `ChatMessageRejectedException`.
  - Términos: Match, Room/WaitingRoom/PrivateRoom, Board, Square, Groove, Pawn, Wall, Move, DrawOffer, Elo, Ranked, Qualified, Invitation, FriendRequest, MatchmakingPool (D-169a); Leaderboard/Ranking (D-106j); `Nickname` en código (D-122a).
  - El sufijo `Client` se queda: nombra una responsabilidad (§2.14.2), no una dirección.
- descartado: llevarlo al estándar (Angel eligió solo el vault).
- dónde vive: solo en el vault. Lo que en el código no lo cumple está en la tarea de quitar los nombres de dirección. José no la ha visto.
