---
tipo: decision
id: D-391j
fecha: 2027-01-01
autor: jose
estado: vigente
tema: interfaz
---
# D-391j · Al volver a la partida vale el aviso más nuevo de cada rival
- Jose aprobó el ajuste que salió al probar el lote 4 de las jugadas (2027-01-01).
- mientras el juego pregunta cómo va la partida, recuerda qué rivales tuvieron un aviso. De ellos vale el aviso; de los demás, la respuesta.
- porqué: al reiniciar el servidor con la partida abierta, el aviso «tu rival volvió» podía llegar antes que una respuesta más vieja, y la tarjeta «perdió la conexión» se quedaba en 0:00 el resto de la partida.
- visto en el juego: cuatro reinicios sin tarjeta pegada, y la tarjeta sí sale cuando el rival no está.
- límite: entrar a la partida desde el menú todavía puede dejarla pegada ([[T-284j-no-dejar-pegada-la-tarjeta-de|T-284j]]).
- dónde vive: el PR Arclyne/bastion#131, abierto y sin fusionar (commit de la rama `match-rival-status`); va después del #130. Detalle en `bastion2.0/context/revision-jugadas/10-ajuste-tarjeta-codigo.md`.
