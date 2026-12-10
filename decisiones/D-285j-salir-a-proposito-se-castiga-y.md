---
tipo: decision
id: D-285j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: reglas
---
# D-285j · Salir a propósito se castiga y una caída espera la reconexión
- sobre: [[T-96j-decidir-la-partida-cuando-un-jugador|T-96j]], [[D-278j-solo-la-conexion-perdida-se-libra|D-278j]], [[D-284j-cerrar-el-juego-en-plena-partida|D-284j]] (resuelve su pendiente), [[CU-17-abandonar-partida|CU-17]] y CU-19 (Reconectar).
- José decidió (2026-12-09, respuesta a la pregunta de la cuenta regresiva): «si el jugador salió por decisión propia, se debe de penalizar; si se desconectó, se debe de dar el tiempo de reconectarse».
- qué cambia: cerrar la ventana durante la cuenta regresiva antes del tablero (`VersusViewModel`, `MatchClockPolicy.OpeningDelaySeconds`) también se toma como decisión propia: el juego salta la cuenta regresiva, muestra el tablero y abre la misma confirmación de D-284j. Si confirma, abandono con derrota, elo y contador; si vuelve, la partida sigue normal.
- qué no cambia: la caída sigue esperando `MatchConnectionPolicy.ReturnDelay` antes de decidir nada (sección 4.5 de la propuesta, CU-19); si el jugador vuelve a tiempo, sigue jugando.
- porqué: sin esto, con el lote 7 cerrar a propósito al ver al rival contaría como conexión perdida sin jugadas, es decir tablas sin elo.
- Claude eligió (sin aprobar): saltar la cuenta regresiva en lugar de mostrar la confirmación encima de ella; así se reutiliza el diálogo de la partida sin otra pantalla. El navegador guarda solo la acción de saltar (no el modelo de vista), para no tener otro campo desechable.
- probado (2026-12-09): `TestVersusViewModel` (saltar avisa el final, detiene el temporizador, no vuelve a avisar cuando pasan los segundos y no hace nada si la cuenta ya terminó); solución 615 + 786 + 1119, compilación sin avisos; mutantes 5 de 5 mueren. En el juego (clasificatoria pedro_peon contra marta_muros), con el cierre enviado unos 0.9 s después del emparejamiento: Marta pasó al tablero con la confirmación y su línea de cierre; al confirmar, su juego se cerró, Pedro vio la victoria por abandono con +15 y la base guardó la derrota de Marta (974 a 959) con su abandono contado. En otra, Marta eligió volver: la partida siguió, movió y Pedro vio la jugada; luego Pedro cerró su ventana en plena partida, confirmó y Marta ganó con +18. Los registros de los dos clientes no tienen avisos ni errores.
- sin probar: matar el proceso (sin mensaje de cierre) no se puede distinguir de una caída; esa salida sigue el camino de la conexión perdida.
- dónde vive: rama local `disconnection-outcome` en el worktree `bastion2.0/wt-desconexion`, séptimo commit, sin push.
