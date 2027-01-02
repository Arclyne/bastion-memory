---
tipo: decision
id: D-394j
fecha: 2027-01-02
autor: jose
estado: vigente
tema: interfaz
---
# D-394j · El final de una partida siempre se ve y un clic de más no lo cierra
- Jose aprobó los lotes 1 a 3 del final de la partida (2027-01-01).
- el resultado sale aunque la partida termine en la cuenta regresiva o mientras el juego se reconecta.
- el resultado, la pregunta de abandonar y la tarjeta de tablas esperan medio segundo antes de aceptar una respuesta. Enter en el resultado no hace nada, a propósito; en la pregunta de abandonar regresa a la partida.
- si se pierde la respuesta al ofrecer tablas, contestarlas o abandonar, el juego pregunta en qué quedó la partida. Con la sesión terminada lleva al inicio.
- porqué: un clic que iba al tablero cerraba el resultado o aceptaba unas tablas, y una respuesta perdida dejaba un tablero que ya no servía.
- visto en el juego. No se vio en una partida de cuatro ni al contestar una oferta con la sesión terminada; esto último tiene prueba automática.
- dónde vive: el PR Arclyne/bastion#132, abierto y sin fusionar (commits de las ramas `match-end-screen` y `match-end-answers`); va después del #131. Detalle en `bastion2.0/context/revision-final-partida/03-lote-1-codigo.md`, `04-lote-2-codigo.md` y `05-lote-3-codigo.md`.
