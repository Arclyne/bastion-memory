---
tipo: decision
id: D-232a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: diseno
---
# D-232a · El enfriamiento del chat es una cubeta de fichas
- sobre: D-231a, `ChatPolicy`, CU-21 (chat)
- Angel decidió (2026-12-04): el enfriamiento del chat deja de ser fijo (antes `ChatPolicy` daba un solo tiempo de espera entre mensajes) y pasa a ser una cubeta de fichas: cada jugador tiene `ChatPolicy.MessageBurstSize` fichas, cada mensaje gasta una y se recarga una cada `ChatPolicy.MessageRefillSeconds`. Quien conversa a ritmo normal puede mandar varios mensajes seguidos; quien hace spam gasta la ráfaga y queda en un mensaje por recarga, como antes. Un intento rechazado no gasta ficha ni retrasa la recarga.
- porqué: con el enfriamiento fijo, quien parte una idea en varios mensajes tenía que esperar entre cada uno. La cubeta es el límite contra spam más usado y sigue frenando al que insiste.
- Claude eligió (sin aprobar): 5 fichas y recarga de 3 s (después de la ráfaga, el ritmo es el mismo de antes); `ChatCooldown` guarda por cuenta un solo instante, cuándo vuelve a estar llena la cubeta, en lugar de contar fichas; el método se llama `TryAllowMessage`. El contrato, el cliente y el rechazo `TooFast` no cambian; el texto «espera unos segundos entre mensajes» sigue siendo correcto.
- descartado: ventana deslizante (N mensajes en T segundos; el bloqueo se siente más brusco); castigo progresivo (se cruza con los silencios de CU-27).
- pendiente: no se revisó si el documento de requisitos fija los 3 segundos en CU-21; si lo hace, actualizarlo. Probar en el juego que se pueden mandar 5 mensajes seguidos y el sexto se rechaza.
- dónde vive: rama `chat-token-bucket`, commit 12fd471, fusionado en main con el PR #78 (2026-12-04), sobre f99ac4d (D-231a). Compila con 0 avisos y pasan las 2,322 pruebas. `TestChatCooldown` (hoy `TestChatRateLimiter`, D-233a) prueba la ráfaga, la recarga y que los intentos rechazados no la retrasan.
