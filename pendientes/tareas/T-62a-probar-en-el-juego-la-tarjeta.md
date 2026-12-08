---
tipo: tarea
id: T-62a
fecha: 2026-11-30
autor: angel
estado: pendiente
grupo: probar
---
# T-62a · Probar en el juego la tarjeta de otro jugador
- porqué: D-150a pasó las pruebas pero nadie ha abierto el juego con dos cuentas que ya jugaron juntas.
- hecho cuando: Angel o José abren la tarjeta de un rival desde la clasificación y desde amigos, ven el marcador y las partidas, y prueban agregar, aceptar, retar, eliminar y reportar.
- bloqueada por: nada. PR #56 en main (a5e8dd9).
- avance (2026-11-30 noche): desde Amigos › Ver perfil la tarjeta de sofia abre con elo por modo, marcador, última partida y Retar, Eliminar y Reportar. Desde la clasificación no abría (ninguna llamada a `GetProfile`); el arreglo a7dd47e ya está en main y falta confirmarlo con la ventana completa.
