---
tipo: decision
id: D-390j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: arquitectura
---
# D-390j · Si falla el guardado de una jugada el servidor revisa si quedó guardada
- Jose aprobó el lote 4 de mover el peón y colocar un muro (2027-01-01).
- cuando la base falla al guardar una jugada, el servidor vuelve a leer la partida. Si la jugada está, sigue y avisa a los jugadores; si no está, responde el error de antes y se puede repetir.
- la bitácora ya no copia la casilla o la ranura que manda un juego cuando no existe en el tablero.
- porqué: si la conexión con la base se corta justo después de guardar, el rival no se enteraba de que era su turno y su reloj ya corría.
- alternativas: que el juego pregunte después de cada error (ya lo hace quien mueve, [[D-389j-el-juego-pregunta-al-servidor-cuando|D-389j]], pero el rival no sabe que debe preguntar); un identificador único por jugada guardado en la base, que pide un script.
- visto en el juego con una copia del servidor que falla al guardar, y comprobado con una base real en una instancia temporal de LocalDB.
- límites: si la base sigue caída al volver a leer, el rival no se entera en ese momento; la jugada que gana la partida se guarda por otro camino y no entra aquí; el reloj sigue corriendo mientras la base no contesta ([[T-140j-huecos-no-cobrar-el-reloj-mientras|T-140j]]).
- dónde vive: el PR Arclyne/bastion#131, abierto y sin fusionar (commit de la rama `match-move-save-check`); va después del #130. Detalle en `bastion2.0/context/revision-jugadas/06-lote-4-codigo.md`.
