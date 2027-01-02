---
tipo: decision
id: D-397j
fecha: 2027-01-02
autor: jose
estado: vigente
tema: reglas
---
# D-397j · Antes de mover pedir tablas o abandonar se cierra lo que ya había vencido
- Jose aprobó el lote 6 del final de la partida (2027-01-02).
- si al llegar la petición ya se había agotado un reloj, o el minuto de un jugador ausente, el servidor cierra eso primero. Si vencieron los dos, cuenta el reloj.
- en una partida de cuatro, el turno que sigue a un reloj agotado empieza cuando el servidor lo revisa, no en el pasado.
- porqué: el servidor revisa los relojes cada segundo, así que quien abandonaba en ese hueco perdía contra un rival que ya no tenía tiempo.
- visto en el juego con una copia del servidor que no revisa los relojes sola, y comprobado con una base real temporal. El turno siguiente en una de cuatro y la salida de un sancionado solo tienen prueba automática.
- Angel la aceptó el 2027-01-02 ([[D-410a-el-reloj-no-se-cobra-durante|D-410a]]).
- dónde vive: el PR Arclyne/bastion#132, fusionado el 2027-01-02 (commit de la rama `match-end-overdue-first`). Detalle en `bastion2.0/context/revision-final-partida/08-lote-6-codigo.md`.
