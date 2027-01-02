---
tipo: decision
id: D-398j
fecha: 2027-01-02
autor: jose
estado: vigente
tema: reglas
---
# D-398j · El tiempo de una falla del servidor no se cobra a los jugadores
- Jose aprobó la opción A del lote 7 del final de la partida (2027-01-02).
- si el servidor pasa más de cinco segundos sin poder revisar los relojes, al recuperarse el turno de cada partida abierta vuelve a empezar con el reloj que tenía, y quien estaba ausente tiene otro minuto. Es la regla que ya se usa al reiniciar el servidor ([[D-093a-la-reconexion-se-arma-con-la|D-093a]]).
- porqué: sin base de datos nadie puede mover, pero el reloj corría y se perdía elo por una falla del servidor.
- alternativas: dejarlo como estaba; una pausa que se vea en las dos pantallas, que pide avisos y una pantalla nuevos.
- visto en el juego con una copia del servidor que se queda sin base, y comprobado con una base real temporal.
- límites: el juego no se entera, así que su reloj sigue bajando en pantalla; una falla de menos de cinco segundos se cobra; si la base deja leer pero no guardar, también.
- Angel la aceptó el 2027-01-02 ([[D-410a-el-reloj-no-se-cobra-durante|D-410a]]).
- dónde vive: el PR Arclyne/bastion#132, fusionado el 2027-01-02 (commit de la rama `match-clock-pause`). Detalle en `bastion2.0/context/revision-final-partida/09-lote-7-codigo.md`.
