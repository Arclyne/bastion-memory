---
tipo: decision
id: D-388j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: interfaz
---
# D-388j · Mover con la sesión terminada lleva al inicio de sesión
- Jose aprobó el lote 2 de mover el peón y colocar un muro, con sus textos (2027-01-01):
  - «No pudimos enviar tu jugada. Inténtalo de nuevo.»
  - «1 muro», en vez de «1 muros».
- si la sesión ya terminó, mover regresa al inicio con «Tu sesión terminó. Vuelve a iniciar sesión.», igual que al reconectarse.
- porqué: el juego pedía intentarlo otra vez, y con la sesión terminada nunca iba a funcionar.
- visto en el juego en español; los textos en inglés no se vieron.
- límite: ofrecer tablas, abandonar y el chat todavía no llevan al inicio.
- dónde vive: el PR Arclyne/bastion#131, abierto y sin fusionar (commit de la rama `match-board-input`); va después del #130. Detalle en `bastion2.0/context/revision-jugadas/04-lote-2-codigo.md`.
