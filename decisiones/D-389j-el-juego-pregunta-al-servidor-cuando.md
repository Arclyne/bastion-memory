---
tipo: decision
id: D-389j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: interfaz
---
# D-389j · El juego pregunta al servidor cuando el tablero puede estar atrasado
- Jose aprobó el lote 3 de mover el peón y colocar un muro (2027-01-01).
- el juego compara el número de cada jugada: ignora las que ya tiene, y pide la partida completa si falta una o si el servidor rechaza la suya.
- una respuesta más vieja que el tablero no se aplica; se pide otra vez, hasta tres veces.
- si el aviso de la propia jugada no llega en cinco segundos, el juego se reconecta.
- si la jugada sí llegó y solo se perdió la respuesta, ya no sale «No pudimos enviar tu jugada».
- en el servidor, pedir la partida marca como conectado solo a quien puede recibir avisos.
- porqué: una respuesta atrasada podía borrar del tablero una jugada más nueva, y sin el aviso propio el juego dejaba mover sobre un tablero viejo.
- visto en el juego, con una sola conexión cortada o congelada.
- límite: con la misma cuenta en dos equipos, los dos pueden terminar en «Sigues en otro dispositivo».
- dónde vive: rama local `match-state-refresh` de Jose, con commit y sin subir; va después de `match-board-input`. Conviene unirla junto con el lote 4. Detalle en `bastion2.0/context/revision-jugadas/05-lote-3-codigo.md`.
