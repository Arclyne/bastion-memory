---
tipo: tarea
id: T-70a
fecha: 2026-11-30
autor: angel
estado: pendiente
grupo: probar
---
# T-70a · Probar en el juego la ventana de elo
- hecho cuando:
  - dos cuentas con elos que se separan más que `MatchmakingPolicy.InitialEloWindow` en el mismo modo y reloj no se emparejan al momento, y sí lo hacen cuando la espera amplía la ventana (D-158a);
  - dos cuentas con elos cercanos se emparejan al momento, como antes;
  - en el modo de cuatro, cuatro cuentas cercanas se emparejan aunque haya en la cola una quinta lejana.
- bloqueada por: nada. PR #61 en main (b424d0b).
- avance (2026-11-30 noche): rayo_veloz (986) y marta_muros (961) en Clásico de 5 min se emparejaron en segundos. Sin probar: que la ventana crezca (hace falta una cuenta a más de `MatchmakingPolicy.InitialEloWindow` de elo) y el caso de cuatro con una quinta lejana.
