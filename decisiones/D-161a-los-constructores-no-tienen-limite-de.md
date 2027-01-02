---
tipo: decision
id: D-161a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
reglas: E-07
---
# D-161a · Los constructores no tienen límite de parámetros
- sobre: 2.2.2
- Angel decidió (2026-12-03): el límite de tres parámetros de la 2.2.2 (E-07) es solo para métodos. Los constructores no tienen restricción de parámetros. Se quita de la regla «El límite aplica también a los constructores» y la frase de la descripción que lo justificaba.
- porqué: el profesor observó que el código está demasiado granular, casi a nivel de método. La causa principal es esta extensión de la regla: para no pasar de tres dependencias se partieron clases por verbo (`RoomMatchService` y `RoomMatchStarter` fuera de `PrivateRoomService`) y se crearon records que solo agrupan dependencias (`MatchMoveFollowUp`, `RoomInvitationDesk`). La frase la agregó Angel en `poijn23/tecnolgiaJuego_Estandar` 8529c23 (2026-10-22, PR #13), sin más justificación que «el riesgo es el mismo al invocar un constructor», que casi no aplica a constructores que arma el contenedor.
- descartado: acotar el límite solo a los constructores que reciben dependencias inyectadas (lo propuso Claude); Angel prefirió quitarlo para todos los constructores.
- reemplaza: D-044j (agrupar dependencias en un record) y D-023j (el constructor primario de un record cuenta para el límite), ambas de José; José debe marcarlas (T-291a).
- código: sin cambios todavía. Qué clases y records se juntan o se quitan se decide aparte.
- dónde vive: `estandar/texto/seccion-02-reglas-de-nombrado.md` (2.2.2) y E-07 en `estandar/reglas.md`. La v2.8 ya lo trae ([[D-404j-el-estandar-v2-8-es-la|D-404j]]).
