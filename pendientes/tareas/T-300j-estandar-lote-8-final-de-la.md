---
tipo: tarea
id: T-300j
fecha: 2027-01-02
autor: jose
estado: pendiente
grupo: estandar
---
# T-300j · Estándar, lote 8: final de la partida y reconexión
- qué corrige: lo que salió en los commits 86 a 98. Lo principal: `ConfirmedMatchSave` llega por el constructor con una interfaz, en vez de crearse con `new`.
- cambia: juego y servidor. Son 20 faltas de la lista.
- reglas de la v2.8: 2.1.4, 2.1.5, 2.11.4, 4.2.1, 4.4.1, 4.5.1, 5.1.1, 9.4.1, 9.7.3, 10.1.1, 10.2.1 y 11.1.1, y acuerdos del equipo.
- cuidado: cambia la consulta de `MatchRepository` que busca el resultado que el jugador no vio: se prueba con una base temporal, con el permiso de José. Hay que encender el servidor una vez. La bitácora tendrá advertencias nuevas en un caso normal, porque lo pide la 11.1.1. Si se acuerda la [[T-292a-jugar-la-partida-en-memoria-y|T-292a]], parte de este código podría sobrar.
- ver en el juego: llegar a la meta, las tablas, abandonar, cortar la conexión y volver.
- código: ya está escrito y probado en una copia. En la computadora de José, `bastion2.0/context/revision-estandar/10-lote-8-codigo.md` lo explica y `parches/lote-08.patch` lo aplica.
- hecho cuando: el lote tiene su commit, pasan las pruebas, se vio en el juego y de [[faltas-al-estandar]] se borraron sus renglones y su fila del plan (lote 8).
- bloqueada por: [[T-299j-estandar-lote-7-nombres-del-juego|T-299j]].
