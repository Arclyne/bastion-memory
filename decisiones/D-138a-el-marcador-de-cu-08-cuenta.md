---
tipo: decision
id: D-138a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: reglas
---
# D-138a · El marcador de CU-08 cuenta la partida de cuatro para quien quedó en mejor lugar
- Angel decidió (2026-11-30): en el marcador entre dos jugadores (CU-08 paso 7, RN-02), una partida de cuatro la gana quien de los dos tiene mejor `Participation.Placement`; en las de dos jugadores se usa `Result` (victoria de uno, del otro o tablas). En cuatro jugadores no hay tablas en el marcador.
- porqué: RN-02 pide contar todas las partidas terminadas que jugaron juntos, también las amistosas de cuatro. La partida de cuatro no termina cuando alguien llega a la meta: los demás siguen jugando por el 2.º, 3.º y 4.º lugar, y cada participante termina con un lugar distinto (`Match.ClassifyAtGoal`, `Match.EndOrPassTurnAfter`), así que el lugar dice quién jugó mejor. Angel primero eligió contar como tablas la partida que ganó un tercero (lo que recomendó Fable 5.2, por apegarse a «resultado» del paso 7) y la cambió al saber que los lugares se juegan hasta el final.
- interpretación: el paso 7 dice «resultado», no lugar; en cuatro jugadores el lugar se toma como el resultado entre los dos. Quien abandona o se queda sin reloj toma el peor lugar libre y por eso pierde el marcador contra los que siguieron.
- descartado: contar como tablas la partida que ganó un tercero (cambiada el mismo día); no contar las partidas de cuatro, o no sumarlas a ninguna casilla, porque contradice RN-02.
- dónde vive: sin código; se aplica al construir la tarjeta de otro jugador (CU-08). Conviene una sola función para el marcador, con pruebas de simetría (lo visto desde cada jugador es el espejo del otro) y de que victorias + victorias + tablas = partidas juntas.
