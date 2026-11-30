---
tipo: decision
id: D-147a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: reglas
---
# D-147a · El elo de cuatro jugadores se calcula por parejas según el lugar
- Angel decidió (2026-11-30): en una partida clasificatoria de cuatro jugadores el elo se calcula por parejas. La partida cuenta como seis duelos según el lugar (`Participation.Placement`): quien quedó arriba le gana a quien quedó abajo. Cada jugador suma (K/3)·(S − E) contra cada uno de sus tres rivales con la fórmula de Elo de D-087a, donde K/3 es `EloPolicy.KFactor` entre el número de rivales.
- porqué: CU-18 RN-04 pide calcular el elo con el elo de entrada de cada participante y su resultado; el lugar es ese resultado en cuatro jugadores, como en el marcador (D-138a). Reutiliza la fórmula actual y con elos iguales el 1.º gana lo mismo que en dos jugadores. Fable 5.2 la recomendó como asesor. Ejemplo (A 1500 1.º, B 1600 2.º, C 1400 3.º, D 1500 4.º): A +16, B 0, C 0, D −16.
- Claude eligió (sin aprobar): sumar los tres duelos sin redondear y redondear una vez por jugador, con el mismo redondeo que el Elo de dos jugadores; los seis duelos usan el elo de entrada, nunca uno ya actualizado. La suma de los cuatro cambios puede desviarse ±1 de cero por el redondeo.
- descartado: comparar contra el elo promedio de los rivales con puntaje por lugar (pide una tabla de puntajes inventada); puntos fijos por lugar (no usa el elo de entrada, contradice CU-18 RN-04); contar solo al ganador contra cada uno (desperdicia el lugar).
- dónde vive: `EloPolicy.CalculateFinalElo` con `EloDuel` y `Match.Rate`, en main desde el PR Arclyne/bastion#54. Quien abandona o se queda sin reloj ya toma el peor lugar libre y no necesita regla aparte.
