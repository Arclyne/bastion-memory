---
tipo: decision
id: D-283j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: reglas
---
# D-283j · La pantalla cuenta la desconexión y si hubo elo
- sobre: [[T-96j-decidir-la-partida-cuando-un-jugador|T-96j]], [[D-282j-el-historial-muestra-el-final-propio|D-282j]], [[D-181a-un-switch-que-solo-convierte-valores|D-181a]], [[D-192a-una-cadena-de-if-que-traduce|D-192a]], [[D-208a-los-miembros-publicos-que-nadie-lee|D-208a]], [[CU-18-finalizar-partida|CU-18]] y [[CU-26-consultar-historial-partidas|CU-26]]; lote 5 de la propuesta (secciones 4.7 y 4.8) en `bastion2.0/context/revision-desconexion/propuesta-desconexion.md`.
- José decidió (2026-12-09, «Sí, lote 5»): el cliente lleva `HasEloChange` a su modelo del historial y lo usa para decir «Sin elo»; el historial nombra el final «Desconexión»; la tablilla de fin explica cómo se decidió una partida de dos cortada por desconexión y avisa cuando el elo no cambia; la franja de la partida dice que un jugador perdió la conexión.
- porqué: con la regla del lote 3 una clasificatoria puede terminar sin elo; si la pantalla siguiera mirando solo si la partida es clasificatoria, mostraría «0 elo» o «+0» y parecería que el jugador empató en puntos.
- Claude eligió (sin aprobar):
  - `HistoryOutcome` pasa a record con propiedades `required` (resultado, final, si hubo elo y cambio de elo), para no pasar de tres parámetros en el constructor.
  - `HistoryLineup` pierde `IsRanked`: después del cambio nadie lo leía (D-208a).
  - La línea del veredicto (nadie había jugado, caminos iguales o ganó el camino más corto) solo aparece en partidas de dos; en cuatro jugadores la partida sigue y el orden sale de las posiciones, así que no hay un veredicto que contar.
  - Un aviso propio para quien sale por desconexión en una partida de cuatro («Saliste por desconexión: no cambia tu elo ni tus estadísticas»), distinto del aviso de la partida de dos.
  - El aviso de la tablilla se generaliza: `NoticeText` y `HasNotice` reemplazan a `HasPrivateNotice`; la privada conserva su texto.
  - En la franja, una salida «por tablas» lanza `ArgumentOutOfRangeException`, porque las tablas terminan la partida entera y nadie sale solo por ellas.
  - Los traductores de un valor a texto siguen como switch expression con su rama nueva, por D-181a y D-192a. La propuesta decía pasar `DescribeEnd` a switch de sentencias; eso contradecía la regla 4.3.2 y la configuración de estilo, y la compilación lo marcaba con IDE0066.
- probado (2026-12-09): `TestHistoryText`, `TestMatchHistoryRowViewModel`, `TestMatchHistoryContractTranslator` (la bandera de elo pasa del contrato al modelo), `TestMatchEndText` nuevo (una fila por final y el veredicto en sus cuatro casos), `TestMatchEndViewModel` (aviso privado, aviso oculto con elo, veredicto en dos jugadores, sin veredicto en cuatro, aviso propio) y `TestMatchAbandonmentViewModel`; dominio 615/615, aplicación 786/786 y cliente 1094/1094, compilación limpia sin avisos. Mutantes: 18 de 20 mueren; los dos que sobreviven (la fila del historial colorea ganancia o pérdida sin mirar si hubo elo) son equivalentes, porque una entrada sin elo siempre trae cambio cero. En el juego: el historial de pedro_peon muestra «Sin elo» en las clasificatorias viejas que no guardaron elo final, ±17 en las recientes y «Sin elo» en una privada nueva; una privada rápida abandonada muestra el aviso de privada en las dos tablillas; una clasificatoria por meta muestra ±17 sin aviso.
- sin probar: la tablilla con el veredicto y el aviso de desconexión, y el texto de la franja, no se pueden ver en el juego hasta que el servidor mande el final por desconexión (lote 7).
- dónde vive: rama local `disconnection-outcome` en el worktree `bastion2.0/wt-desconexion`, quinto commit, sin push.
