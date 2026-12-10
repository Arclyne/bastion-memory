---
tipo: decision
id: D-282j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: reglas
---
# D-282j · El historial muestra el final propio y si hubo elo
- sobre: [[T-96j-decidir-la-partida-cuando-un-jugador|T-96j]], [[D-281j-la-regla-de-la-desconexion-vive|D-281j]], [[D-208a-los-miembros-publicos-que-nadie-lee|D-208a]] y [[CU-26-consultar-historial-partidas|CU-26]]; lote 4 de la propuesta (secciones 4.3 y 4.7) en `bastion2.0/context/revision-desconexion/propuesta-desconexion.md`.
- José decidió (2026-12-09, «Sí, lote 4»): el contrato aprende el final `Disconnection` y `MatchHistoryEntry` lleva `HasEloChange`; el cliente de red traduce el valor nuevo antes de que el servidor lo mande (lote 7).
- porqué: si el servidor mandara un valor que el contrato del cliente no declara, la serialización fallaría y el cliente no leería el fin de la partida; y sin `HasEloChange` una partida sin elo no se distingue de una que dejó el elo igual.
- Claude eligió (sin aprobar):
  - `Participation.HasEloChange()` (elo inicial y final presentes) en el dominio, en vez de calcularlo en el Host «si es clasificatoria y tiene elo inicial y final»: una privada nunca tiene elo final, así que mirar el tipo sobra.
  - `PlayedMatch.FindOwnEndReason()` en la aplicación: el final de la propia participación y, si no tiene, el de la partida. Primero se escribió en `Match`, pero la consulta del historial carga la partida sin sus participaciones y el historial dejó de abrir en el juego; `PlayedMatch` ya trae la participación propia.
  - El historial del Host usa ese final propio; así, en cuatro jugadores, quien salió antes ve su propio final y no el de la partida (antes mostraba el de la partida).
  - `HistoryOutcome` del cliente de red no cambia en este lote (límite de tres parámetros y D-208a); el lote 5 lleva `HasEloChange` al modelo y a las pantallas.
- probado (2026-12-09): `TestPlayedMatch` (final propio en cuatro jugadores, quien salió mientras otros siguen, quien sigue jugando lanza), tres pruebas de `HasEloChange` en `TestParticipation` y `TestMatchContractTranslator` (una fila por valor y un valor desconocido que lanza); dominio 615/615, aplicación 786/786 y cliente 1043/1043. Mutantes: 8 de 9 mueren; el que sobrevive (mirar solo el elo final) es equivalente, porque el dominio solo registra elo final a quien tiene elo inicial. En el juego, el historial de pedro_peon abrió sus tres páginas: privadas «Sin elo», clasificatorias con su elo y la de cuatro jugadores con −24; una clasificatoria nueva terminó por meta con ±17 y apareció arriba del historial.
- sin probar: los traductores del Host no tienen pruebas en esta rama (llegan con el PR de pruebas del Host); en la base local no hay ninguna partida de cuatro donde el final propio difiera del de la partida.
- pendiente: la compilación avisa IDE0072 en `HistoryText` y `MatchEndText` del cliente hasta el lote 5.
- lección: `dotnet test` no recompila el Host, que ningún proyecto de pruebas referencia; antes de la prueba en el juego hay que compilar la solución entera.
- dónde vive: rama local `disconnection-outcome` en el worktree `bastion2.0/wt-desconexion`, cuarto commit, sin push.
