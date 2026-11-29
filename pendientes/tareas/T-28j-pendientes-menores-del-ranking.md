---
tipo: tarea
id: T-28j
fecha: 2026-11-28
autor: jose
estado: pendiente
grupo: construir
---
# T-28j · Pendientes menores del ranking
- hecho cuando:
  - un apodo de 30 letras no pisa el elo en las filas del ranking ni el botón «Más» en `FriendRowView`. Gum trae recorte con puntos suspensivos (`TextOverflowHorizontalMode`), pero el proyecto aún no lo usa;
  - se revisó si la barra de desplazamiento tapa el botón «Más» en `FriendListView` cuando hay más amigos de los que caben. En el ranking tapaba el elo y se corrigió con `ScrollBarAllowance`;
  - el aviso «Nadie se llama…» tiene ancho fijo, para que una búsqueda larga no salga de la tarjeta. Pasa igual en `FriendListView`;
  - las demás pantallas vuelven al inicio de sesión cuando la sesión venció, como el ranking (D-105j).
- bloqueada por: nada.
