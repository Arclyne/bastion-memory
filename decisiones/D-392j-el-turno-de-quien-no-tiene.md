---
tipo: decision
id: D-392j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: reglas
---
# D-392j · El turno de quien no tiene jugadas pasa solo
- Jose aprobó la opción A de la [[Q-30j-huecos-que-hace-un-peon-que|Q-30j]] (2027-01-01). Falta que Angel la vea, porque cambia una regla del juego.
- en partidas de cuatro, el turno va al siguiente jugador que pueda mover su peón o colocar un muro. El servidor lo revisa después de cada jugada y cada vez que alguien sale, por abandono, por reloj o por desconexión.
- el jugador saltado lee «No tenías jugadas posibles, así que tu turno pasó.» y su reloj no corre. Si su peón no puede moverse pero todavía cabe un muro, al elegirlo lee «Tu peón no puede moverse. Coloca un muro.»
- porqué: la partida se detenía hasta que se acababa el reloj de ese jugador, y entonces el servidor lo sacaba.
- descartado: un botón «Pasar» (B), rechazar el muro que encierra (C, no alcanza porque un peón también encierra) y mandar la lista de jugadas posibles (D).
- siempre hay alguien que puede jugar, porque ningún muro puede cerrar el último camino a una meta; el razonamiento está en `bastion2.0/context/revision-jugadas/07-lote-5-codigo.md`.
- visto en el juego con una partida de cuatro: el salto después de una jugada y después de un abandono, y el turno que vuelve cuando se abre el paso. El reloj agotado y la desconexión solo tienen prueba automática.
- límites: el turno saltado no se guarda como jugada, y quien se está reconectando no ve el aviso.
- dónde vive: el PR Arclyne/bastion#131, abierto y sin fusionar (commit de la rama `match-skipped-turn`); va después del #130.
