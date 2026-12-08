---
tipo: decision
id: D-235a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: revision
---
# D-235a · La recuperación tras un reinicio pasa a MatchConnectionService
- sobre: revisión de clases y métodos que solo pasan la llamada (grupo C), D-234a, D-093a
- Angel decidió (2026-12-04): `RecoverMatchesAfterRestart` pasa de `MatchRecoveryService` a `MatchConnectionService` (y a `IMatchConnectionService`, con la misma documentación). Se borran `MatchRecoveryService`, `IMatchRecoveryService`, su registro y `TestMatchRecoveryService`; sus 3 pruebas pasan a `TestMatchConnectionService`. `MatchConnectionWatcher` pide `IMatchConnectionService` al arrancar.
- porqué: la clase tenía un solo método, llamado una vez al arrancar, sobre el mismo dato y la misma regla que el servicio de conexión: un reinicio es que todos los jugadores se cayeron a la vez. No pasaba la llamada, pero hacía poco y era del mismo tema.
- descartado: dejarla aparte (el arranque y la conexión en vivo son momentos distintos, pero el dato y la regla son los mismos). `MatchmakingDispatcher` se queda aunque tenga un método: coordina la bolsa, los avisos y la creación de partidas, y esa lógica no debe subir al Host.
- dónde vive: rama `verify-session-directly`, commit ed762c1, fusionado en main con el PR #80 (2026-12-04), encima de D-234a. Compila con 0 avisos y pasan las 2,322 pruebas (las 3 de recuperación solo cambian de clase).
