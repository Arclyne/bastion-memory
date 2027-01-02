---
tipo: tarea
id: T-298j
fecha: 2027-01-02
autor: jose
estado: pendiente
grupo: estandar
---
# T-298j · Estándar, lote 6: nombres del servidor
- qué corrige: acciones que contestan un `bool` sin decir qué significa, `bool` sin prefijo, `PlayerDevices` en plural, propiedades con `=>` y la bitácora de `PeriodicReviewService`.
- cambia: servidor. Son 13 faltas de la lista.
- reglas de la v2.8: 2.1.4, 2.1.5, 2.2.3, 2.4.1, 2.11.4 y 10.1.1.
- cuidado: los mensajes de las tareas que se repiten salen con el nombre de la clase base y agregan `Review=`.
- ver en el juego: una partida completa; el compilador avisa si falta un nombre.
- código: ya está escrito y probado en una copia. En la computadora de José, `bastion2.0/context/revision-estandar/08-lote-6-codigo.md` lo explica y `parches/lote-06.patch` lo aplica.
- hecho cuando: el lote tiene su commit, pasan las pruebas, se vio en el juego y de [[faltas-al-estandar]] se borraron sus renglones y su fila del plan (lote 6).
- bloqueada por: [[T-297j-estandar-lote-5-return-condiciones-y|T-297j]].
