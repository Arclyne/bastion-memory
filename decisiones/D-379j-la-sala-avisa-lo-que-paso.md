---
tipo: decision
id: D-379j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: interfaz
---
# D-379j · La sala avisa lo que pasó y quién es el nuevo anfitrión
- Jose aprobó el lote 2 de las salas privadas y sus textos (2027-01-01):
  - «Ya no estás en esa sala.», y regresas al menú.
  - «Ahora eres el anfitrión. Inicia la partida cuando todos estén listos.», si queda alguien más en la sala.
  - «Ahora eres el anfitrión. Comparte el código para que entre alguien más.», si te quedaste solo. Se quita cuando entra alguien.
  - el botón del anfitrión dice «Salir de la sala» si hay más gente y «Cerrar sala» si está solo.
  - «Ese modo o reloj no está disponible. Elige otro.»
- si la sesión terminó, el juego regresa al inicio de sesión, como las demás ventanas.
- porqué: la sala cambiaba de anfitrión en silencio, y quien ya no estaba en ella seguía viéndola.
- visto en el juego en los dos idiomas.
- dónde vive: el PR Arclyne/bastion#130, fusionado el 2027-01-02 (rama `private-rooms`, commit del lote 2). Detalle en `bastion2.0/context/revision-salas/04-lote-2-codigo.md`.
