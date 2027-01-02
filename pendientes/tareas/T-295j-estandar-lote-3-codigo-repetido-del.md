---
tipo: tarea
id: T-295j
fecha: 2027-01-02
autor: jose
estado: pendiente
grupo: estandar
---
# T-295j · Estándar, lote 3: código repetido del juego
- qué corrige: los avisos del código por correo (`EmailCodeTracker`), la pausa de medio segundo antes de contestar una ventana (`AnswerPause`, en siete ventanas) y los reintentos (`RequestRetryPolicy`).
- cambia: juego. Son 6 faltas de la lista.
- reglas de la v2.8: 4.4.1, 4.4.2 y 6.2.
- cuidado: los tiempos no cambian, pero la pausa de todas las ventanas pasa a medirse con un cronómetro y no con la hora de la computadora.
- ver en el juego: el código por correo al entrar y en Ajustes, las ventanas con pausa y cancelar una búsqueda o salir de una sala sin conexión.
- código: ya está escrito y probado en una copia. En la computadora de José, `bastion2.0/context/revision-estandar/05-lote-3-codigo.md` lo explica y `parches/lote-03.patch` lo aplica.
- hecho cuando: el lote tiene su commit, pasan las pruebas, se vio en el juego y de [[faltas-al-estandar]] se borraron sus renglones y su fila del plan (lote 3).
- bloqueada por: [[T-294j-estandar-lote-2-codigo-repetido-del|T-294j]].
