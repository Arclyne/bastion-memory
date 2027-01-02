---
tipo: decision
id: D-393j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: interfaz
---
# D-393j · La ultima jugada se ve en el tablero
- Jose aprobó la opción A (2027-01-01): el peón se desliza a su casilla en un cuarto de segundo, la casilla que dejó queda marcada y el muro nuevo se dibuja más claro. Las marcas se quitan con la siguiente jugada.
- porqué: el peón aparecía de golpe, y quien no estaba mirando no sabía qué había cambiado.
- descartado: dejarlo igual (B) y un historial de jugadas con su notación (C), que es una funcionalidad aparte con su propio diseño. CU-13 y CU-14 piden ese historial, así que queda una diferencia con el caso de uso.
- los colores se eligieron comparando varios en el mismo tablero: blanco translúcido para la casilla (`Palette.VacatedSquare`) y `AccentSoft` para el muro (`Palette.NewestWall`).
- visto en el juego en partidas de cuatro: mover, saltar, colocar un muro, volver a la partida y entrar a otra sin cerrar el juego. No se vio en el tablero rápido ni en la ventana más chica.
- límites: al volver a la partida solo se marca un muro, porque el servidor no manda de dónde venía el peón; y en un salto, un peón atraviesa al otro por un instante.
- dónde vive: el PR Arclyne/bastion#131, abierto y sin fusionar (commit de la rama `match-last-move`); va después del #130. Detalle en `bastion2.0/context/revision-jugadas/08-lote-6-codigo.md`.
