---
tipo: decision
id: D-233a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: revision
---
# D-233a · ChatCooldown pasa a llamarse ChatRateLimiter
- sobre: D-232a, D-231a, E-11, §2.14.2
- Angel decidió (2026-12-04): la clase que limita los mensajes del chat se llama `ChatRateLimiter` (antes `ChatCooldown`), con su interfaz `IChatRateLimiter` y su prueba `TestChatRateLimiter`. El método `TryAllowMessage`, el rechazo `TooFast` y el texto que ve el jugador no cambian.
- porqué: con la cubeta de fichas (D-232a) la clase ya no arranca una espera después de cada mensaje; decide si el jugador todavía puede mandar uno. «Cooldown» describía la espera fija de antes. «Rate limiter» es el nombre común de este mecanismo contra spam, cumple E-11 (sustantivo en singular) y la §2.14.2 acepta sustantivos que dicen lo que hace la clase.
- Claude eligió (sin aprobar): el candado se llama `_rateLimitLock` (antes `_cooldownLock`) y los campos y parámetros `_chatRateLimiter`/`chatRateLimiter`. La prueba de `PrivateChatService` parte su constructor en varias líneas porque con el nombre nuevo pasaba de 120 caracteres.
- descartado: `ChatFloodGuard` (más del juego, pero menos conocido para quien lea el código); dejar `ChatCooldown` (no rompe reglas, pero ya no dice lo que hace la clase).
- dónde vive: rama `chat-token-bucket`, commit db28179, fusionado en main con el PR #78 (2026-12-04), sobre 12fd471 (D-232a). Compila con 0 avisos, pasan las 2,322 pruebas y no queda «cooldown» en el código C#. Los mensajes de los commits f99ac4d y 12fd471 todavía dicen «cooldown»: es historial. Encima va e465636, que agrega la línea en blanco antes de `_fullRefill` en `TestChatRateLimiter` (aviso de Qodana en el PR: el `.editorconfig` pide una línea en blanco alrededor de cada campo de varias líneas).
