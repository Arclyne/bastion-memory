---
tipo: tarea
id: T-296j
fecha: 2027-01-02
autor: jose
estado: pendiente
grupo: estandar
---
# T-296j · Estándar, lote 4: guardas al inicio
- qué corrige: métodos con todo su trabajo dentro de un `if`: pasan a salir antes con `return`.
- cambia: juego y servidor. Son 20 faltas de la lista.
- reglas de la v2.8: 4.2.1.
- cuidado: la condición se escribe al revés; un error ahí cambia lo que hace el método.
- ver en el juego: Tab y Enter en el inicio de sesión, la búsqueda, la tarjeta de un jugador, las salas y el tablero.
- código: ya está escrito y probado en una copia. En la computadora de José, `bastion2.0/context/revision-estandar/06-lote-4-codigo.md` lo explica y `parches/lote-04.patch` lo aplica.
- hecho cuando: el lote tiene su commit, pasan las pruebas, se vio en el juego y de [[faltas-al-estandar]] se borraron sus renglones y su fila del plan (lote 4).
- bloqueada por: [[T-295j-estandar-lote-3-codigo-repetido-del|T-295j]].
