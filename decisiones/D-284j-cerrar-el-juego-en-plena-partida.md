---
tipo: decision
id: D-284j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: reglas
---
# D-284j · Cerrar el juego en plena partida pide confirmar el abandono
- sobre: [[T-96j-decidir-la-partida-cuando-un-jugador|T-96j]], [[D-278j-solo-la-conexion-perdida-se-libra|D-278j]] y [[CU-17-abandonar-partida|CU-17]] (disparador «cerrar el juego», FA-02, EX-02 y EX-03); lote 6 de la propuesta (sección 4.8) en `bastion2.0/context/revision-desconexion/propuesta-desconexion.md`.
- José decidió (2026-12-09, «Sí, lote 6»): si el jugador cierra la ventana con su partida en curso, el juego cancela el cierre y abre la confirmación de abandonar; si confirma, el abandono cuenta como el del botón (derrota, elo y contador) y el juego se cierra; si vuelve, sigue jugando. El servidor no cambia.
- porqué: con D-278j la conexión perdida deja de costar elo en el lote 7; sin esta confirmación, cerrar la ventana a propósito saldría gratis.
- técnica: `ExitingEventArgs.Cancel` en `Game.OnExiting` de MonoGame 3.8.5. Funciona en la ventana de DesktopGL en Windows: comprobado en el juego con el mensaje de cierre de la ventana, el mismo que manda la X.
- Claude eligió (sin aprobar):
  - Después de confirmar desde el cierre, el juego se cierra aunque el abandono falle (servidor caído, conexión perdida, error del servidor, sesión vencida o «no estás en esa partida»), como dicen la sección 4.8 y CU-17 EX-02 («el Jugador ya confirmó que quiere irse»). La tabla de lotes de la propuesta decía lo contrario; si se quedara abierto, con el servidor caído el jugador no podría cerrar el juego. Si el abandono no llegó, el servidor lo verá como conexión perdida.
  - Si el servidor dice que el jugador ya no está en la partida, el juego se cierra sin pasar por el menú.
  - Cerrar mientras está abierta la confirmación del botón agrega la línea del cierre, y al confirmar el juego se cierra.
  - El navegador se divide en una pregunta (`ShouldHoldGameExit`) y una orden (`OpenMatchExitConfirmation`) en lugar del `HoldExitForMatch` de la propuesta, y recuerda que la salida ya se confirmó: el aviso de fin de partida puede llegar después de que el juego pide cerrarse, y sin esa marca el segundo cierre se detendría otra vez.
  - Texto de la línea: «Cerrar el juego abandona la partida. Si confirmas, el juego se cierra.»
- probado (2026-12-09): `TestMatchAbandonmentViewModel` (la confirmación de salida se abre y muestra la línea; el botón no la muestra; volver la borra; confirmar desde el cierre abandona y pide cerrar; desde el botón no lo pide; cerrar con la confirmación del botón abierta sí; volver y luego confirmar con el botón no; las cinco fallas piden cerrar igual; «no estás en la partida» no regresa al menú) y `TestMatchViewModel` (la partida propia sigue en curso al empezar y cuando sale un rival; termina con el fin de la partida y con la salida propia; la confirmación de salida abre el diálogo con la línea); dominio 615/615, aplicación 786/786 y cliente 1115/1115, compilación sin avisos. Mutantes: 10 de 10 mueren. En el juego (clasificatoria pedro_peon contra marta_muros): cerrar la ventana de Marta mostró la confirmación con la línea y con «Perderás 15 de elo»; volver siguió la partida; el botón «Salir de la partida» abrió la confirmación sin la línea; cerrar otra vez y confirmar cerró el juego de Marta, Pedro vio la victoria por abandono con +15 y la base guardó la derrota de Marta (971 a 956) con su abandono contado; cerrar en la tablilla de fin y en el menú cerró sin preguntar; una clasificatoria completa por meta dio ±18; los registros de los dos clientes no tienen avisos ni errores.
- sin probar: `Navigator` y `BastionGame` no tienen pruebas unitarias (el navegador necesita la conexión real y el juego es MonoGame); se probaron en el juego. Terminar el proceso no se repitió: el servidor no cambió y el lote 3 ya mostró que cuenta como caída.
- pendiente: la cuenta regresiva antes del tablero (`VersusViewModel`, `MatchClockPolicy.OpeningDelaySeconds`) no detiene el cierre, porque todavía no hay partida en pantalla. Con el lote 7, cerrar ahí a propósito contaría como conexión perdida sin jugadas, es decir tablas sin elo. Resuelto el mismo día en [[D-285j-salir-a-proposito-se-castiga-y|D-285j]]: también se pregunta ahí.
- dónde vive: rama local `disconnection-outcome` en el worktree `bastion2.0/wt-desconexion`, sexto commit, sin push.
