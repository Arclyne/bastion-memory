---
tipo: tarea
id: T-299j
fecha: 2027-01-02
autor: jose
estado: pendiente
grupo: estandar
---
# T-299j · Estándar, lote 7: nombres del juego
- qué corrige: lo mismo en el juego: `bool` sin prefijo, parámetros con verbo, manejadores sin `Handle` y `IsConnected` y `ConnectionNumber` como métodos.
- cambia: juego. Son 19 faltas de la lista.
- reglas de la v2.8: 2.1.4, 2.1.5, 2.1.6, 2.2.3, 2.11.4, 2.12.2, 2.14.4 y 4.2.1.
- cuidado: ninguno especial; son muchos renglones y el compilador avisa si falta uno.
- ver en el juego: el menú, una sala y una partida.
- código: ya está escrito y probado en una copia. En la computadora de José, `bastion2.0/context/revision-estandar/09-lote-7-codigo.md` lo explica y `parches/lote-07.patch` lo aplica.
- hecho cuando: el lote tiene su commit, pasan las pruebas, se vio en el juego y de [[faltas-al-estandar]] se borraron sus renglones y su fila del plan (lote 7).
- bloqueada por: [[T-298j-estandar-lote-6-nombres-del-servidor|T-298j]].
