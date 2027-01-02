---
tipo: decision
id: D-376j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: servidor
---
# D-376j · Una revisión que falla no apaga el servidor
- Jose aprobó la opción A del lote 7 de «Buscar partida» (2027-01-01): los cinco servicios de fondo (búsqueda, relojes, cierres pendientes, invitaciones a salas y sesiones vencidas) comparten una clase, `PeriodicReviewService`, que anota el error no previsto y corre la siguiente revisión. Falta que Angel la vea: [[Q-46j-si-el-servidor-sigue-despues-de|Q-46j]].
- porqué: cualquier error no previsto en uno de ellos apagaba el servidor completo y cortaba todas las partidas.
- los errores ya previstos, como los de la base, se siguen atendiendo donde estaban.
- además, cada pareja de la cola se crea en su propia tarea: si una falla, las otras salen.
- descartado: pedirle a .NET que ignore la falla (B) y dejar que otro programa levante el servidor (C).
- visto con dos copias del servidor que fallan a pedido: con el código anterior se apaga en un segundo; con este lote la partida en curso siguió, los que buscaban esperaron y la bitácora guardó el tipo y el origen del error, sin su texto.
- límite: si el error se repite, la bitácora recibe un mensaje por segundo. En vivo solo se provocó en la búsqueda; los otros cuatro tienen prueba automática.
- dónde vive: el PR Arclyne/bastion#129, fusionado el 2027-01-02 (rama `match-search-background-failures`). Detalle en `bastion2.0/context/revision-buscar-partida/09-lote-7-codigo.md`.
