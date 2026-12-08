---
tipo: tarea
id: T-86a
fecha: 2026-12-04
autor: angel
estado: pendiente
grupo: ahora
---
# T-86a · Probar en el juego la foto del lobby y del ranking
- porqué: D-245a cambió el chip del menú y las filas del ranking sin abrir el juego; las pruebas no ven Gum.
- hecho cuando: con el parche aplicado (servidor y cliente), el chip de arriba a la izquierda muestra la foto de Angel; al cambiarla o quitarla en Editar perfil el chip cambia; en el ranking cada jugador con foto la muestra y los demás su icono, también la fila propia; un invitado ve el primer icono.
- bloqueada por: aplicar `avatar-lobby-ranking.patch` en el repositorio del Mac y reiniciar el servidor.
