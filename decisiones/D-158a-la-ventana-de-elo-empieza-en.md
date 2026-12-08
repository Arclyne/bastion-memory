---
tipo: decision
id: D-158a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: reglas
---
# D-158a · La ventana de elo empieza en cien y crece con la espera
- Angel decidió (2026-11-30): construir la ventana de elo de CU-09 RN-03 (paso 11) antes que la hoja rápida (FA-02) y el aviso de búsqueda lenta (FA-06). La ventana mide `MatchmakingPolicy.InitialEloWindow` y crece `MatchmakingPolicy.EloWindowGrowth` por cada `MatchmakingPolicy.EloWindowGrowthInterval` de espera, sin tope (`MatchmakingPolicy.GetEloWindow`); Angel eligió esos números entre tres opciones. Al aviso de presencia de los 15 minutos ya abarca a casi cualquiera, así que nadie se queda sin partida.
- Claude eligió (sin aprobar):
  - Dos búsquedas pueden enfrentarse si la diferencia de elo cabe en la ventana más ancha de las dos, es decir, la de quien lleva más tiempo esperando (`MatchSearch.CanFace`).
  - En cada revisión, por modo y reloj, quien lleva más tiempo esperando escoge primero; se le suman los candidatos más cercanos en elo que puedan enfrentarse con todos los ya reunidos (dos en clásico y rápida, cuatro en el modo de cuatro). Si no se completa, espera a la siguiente revisión y escoge el siguiente.
  - El elo se lee una vez al entrar a la cola (`IMatchRepository.FindEloRating`, 1000 si no hay estadística) y se guarda en la búsqueda en memoria; la base no cambia (CU-09 paso 8 y REQ D-24). La partida sigue guardando el elo de entrada que lee `RankedMatchCreator` (RN-04).
- porqué: RN-03 pide una ventana que se amplíe con la espera, pero no da números ni dice qué ventana manda. Con la de quien más espera, alguien muy fuerte o muy nuevo no queda atorado mientras los del medio se emparejan entre sí. Fable 5.2 lo revisó como asesor: recomendó la ventana más ancha y escoger al más cercano en elo, porque tomar al primero que cabe podía atorar una partida de cuatro que sí era posible.
- descartado: ventanas que crecen más rápido (±100 con +100 o ±200 con +100 cada 30 s, Angel); exigir que la diferencia quepa en las dos ventanas (el jugador lejano espera a que crezca la ventana del recién llegado); un tope a la ventana (contradice RN-03); guardar el elo en la cola o leerlo en cada revisión (consulta repetida); buscar todas las combinaciones de cuatro (sobreingeniería).
- dónde vive: rama `elo-window`, PR Arclyne/bastion#61, fusionado en main b424d0b el 2026-11-30; falta probar en el juego que la ventana crece (T-70a). FA-07 (volver a la cola con el tiempo acumulado, RN-07) sigue sin construir.
