---
tipo: decision
id: D-280j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: reglas
---
# D-280j · El final por desconexión se guarda como DISCONNECTION
- sobre: [[T-96j-decidir-la-partida-cuando-un-jugador|T-96j]], [[D-279j-la-distancia-a-la-meta-se|D-279j]], [[D-141a-los-scripts-sql-se-corren-con|D-141a]]; lote 2 de la propuesta (sección 4.3) en `bastion2.0/context/revision-desconexion/propuesta-desconexion.md`.
- José decidió (2026-12-09, «Sí, lote 2»): aprueba el script `database/19_add_disconnection_end.sql` y correrlo en su base local.
- porqué: un solo valor nuevo dice por qué terminó la partida y por qué no movió el elo, sin columna nueva; la restricción de la base impide que se escriba un final que no existe.
- Claude eligió (sin aprobar):
  - el script quita y vuelve a crear `CK_Match_EndReason` y `CK_Participation_EndReason` solo si no tienen `DISCONNECTION`, así que se puede correr de nuevo;
  - lleva el orden de corrida en el encabezado, como el 17 y el 18, pero sin separadores de sección (8.2.2 solo admite el encabezado);
  - `02_create_tables.sql` no cambia, igual que con los scripts correctores anteriores.
- probado (2026-12-09, base local de José, con `sqlcmd -E` y el servidor apagado): dos vueltas sin error y una tercera sin cambiar la fecha de modificación de las restricciones; dentro de una transacción deshecha, las dos tablas aceptan `DISCONNECTION`, `Match` rechaza un valor desconocido y `Participation` rechaza `DRAW` (error 547). En el juego, una partida clasificatoria terminó por meta y se guardó igual que antes (elo, resultado y estadísticas).
- pendiente: correrlo en la base de Angel con el comando de D-141a antes de abrir un servidor con el lote 7; va en el aviso del lote 8.
- descartado: columna `Match.IsRated`, guardar el elo final igual al inicial y reutilizar `DRAW` o `ABANDONMENT` (sección 4.3 de la propuesta).
- dónde vive: rama local `disconnection-outcome` en el worktree `bastion2.0/wt-desconexion`, segundo commit, sin push.
