---
tipo: decision
id: D-281j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: reglas
---
# D-281j · La regla de la desconexión vive en Match
- sobre: [[T-96j-decidir-la-partida-cuando-un-jugador|T-96j]], [[D-278j-solo-la-conexion-perdida-se-libra|D-278j]], [[D-279j-la-distancia-a-la-meta-se|D-279j]], [[D-280j-el-final-por-desconexion-se-guarda|D-280j]], [[D-147a-el-elo-de-cuatro-jugadores-se|D-147a]]; lote 3 de la propuesta (secciones 4.2 y 4.4) en `bastion2.0/context/revision-desconexion/propuesta-desconexion.md`.
- José decidió (2026-12-09, «Sí, lote 3»): la regla se escribe en `Match` y el servidor sigue con el camino de hoy hasta el lote 7. Eligió ese botón en lugar de «Primero la pregunta 12», así que se tomó la respuesta por defecto de la pregunta 12: en cuatro jugadores sin jugadas solo sale el ausente y los demás siguen.
- porqué: la regla depende solo del estado de la partida (jugadas, tablero, lugares, elo), y `Match` ya decide los otros finales; así el servidor solo la llama.
- Claude eligió (sin aprobar):
  - `Match.ResolveAbsence(now, boardSize)`: toma al ausente más antiguo y fija el fin en su desconexión más `MatchConnectionPolicy.ReturnDelay`; en dos jugadores, sin jugadas son tablas y con jugadas gana el camino más corto (caminos iguales, tablas), con final `Disconnection`; en cuatro, el ausente sale con el peor lugar libre y final `Disconnection`.
  - `HasAbsenceToResolve(now)` en vez de cambiar `HasAbsentPlayerToTakeOut`: acepta dos jugadores con los dos fuera. Se agregó aparte porque el método viejo lo usa el servidor de hoy; el lote 7 borra el par viejo.
  - `ShouldAwardElo()` en vez del `AwardsElo` de la propuesta, porque la regla 2.2.3 del estándar pide prefijo Is/Are/Has/Can/Should en los métodos booleanos.
  - `Participation.HasEndedByDisconnection()` público y `RecordDisconnection()` interno; el cálculo de elo devuelve `Lookup<short>` y queda sin dato para quien salió por desconexión o para quien no tiene ningún rival con elo.
  - `AcceptDraw` y la regla nueva comparten `FinishInDraw`; el mensaje repetido de la excepción pasa a una constante (regla 4.4.2).
- probado (2026-12-09): `TestMatchDisconnection`, 33 pruebas y 39 casos (particiones y límites de D-275j, una aserción); dominio 612/612, aplicación 781/781 y cliente 1036/1036. Mutantes: 33 de 37 mueren; 4 equivalentes o inalcanzables (la regla sin jugadas da lo mismo que medir caminos porque las salidas son simétricas; las guardas de `RecordDisconnection` y del encierro no se alcanzan desde fuera; la guarda de estado de `HasAbsenceToResolve` sobra porque una partida terminada ya no tiene participaciones abiertas). En el juego, una clasificatoria terminó por meta como antes (±17) y una caída de 60 s siguió siendo abandono con elo y contador, como debe ser hasta el lote 7.
- pendiente: el traductor de finales del Host avisa IDE0072 porque el contrato todavía no tiene el valor nuevo; lo resuelve el lote 4.
- descartado: dejar la regla en `MatchCloser` (dominio anémico, sección 4.2 de la propuesta).
- dónde vive: rama local `disconnection-outcome` en el worktree `bastion2.0/wt-desconexion`, tercer commit, sin push.
