---
tipo: decision
id: D-387j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: interfaz
---
# D-387j · El tablero no recibe clics ni teclas con una ventana encima
- Jose aprobó el lote 1 de mover el peón y colocar un muro (2027-01-01).
- mientras hay una ventana abierta, y medio segundo después de cerrarla, ningún clic ni tecla llega al tablero.
- un clic en cualquier parte del propio peón lo selecciona, y Escape lo suelta.
- un muro que ya se envió no se puede girar, mover ni cancelar hasta que conteste el servidor.
- porqué: Enter colocaba un muro detrás de «¿Abandonar la partida?», y cancelar un muro enviado no lo detenía.
- también: «Ofrecer tablas» ya no tapa «Rotar» ni el aviso de una jugada fallida, y la instrucción del muro tiene su propio fondo.
- visto en el juego.
- límite: en la ventana de 1024×600 el chat todavía tapa una parte de «Cancelar».
- dónde vive: el PR Arclyne/bastion#131, abierto y sin fusionar (commit de la rama `match-board-input`); va después del #130. Detalle en `bastion2.0/context/revision-jugadas/03-lote-1-codigo.md`.
