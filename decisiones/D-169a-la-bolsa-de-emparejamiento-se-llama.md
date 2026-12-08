---
tipo: decision
id: D-169a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-169a · La bolsa de emparejamiento se llama MatchmakingPool
- sobre: D-168a
- Angel decidió (2026-12-03): renombrar `MatchmakingQueue` a `MatchmakingPool`, con `IMatchmakingPool`, `QueueReview` → `PoolReview` y sus pruebas (`TestMatchmakingPool`).
- porqué: no es una cola (no atiende en orden de llegada; empareja por Elo entre los que esperan), y CA1711 reserva el sufijo `Queue` para tipos que sí son colas. El nombre debe decir lo que es.
- Claude eligió (sin aprobar): también cambiar los nombres de parámetros y campos (`matchmakingPool`, `poolReview`), los nombres de pruebas que decían `JoinsQueue` y el texto "matchmaking queue" de la documentación de `IMatchmakingService`. No se tocaron los `Queue<T>` reales (chat del lobby, muros, intentos de código, sala privada).
- cómo quedó: compila sin errores, CA1711 ya no avisa y pasan las 2,317 pruebas. Quedan 154 avisos (IDE0300 88, IDE0301 21, IDE0305 4, CA2213 22, IDE0270 15, IDE0017 2, CA1001 2).
- descartado: suprimir CA1711 o dejar el nombre.
- dónde vive: rama local `qodana-recommended-profile`, commit d5368e0 sin push.
