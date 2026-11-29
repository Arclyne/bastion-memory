---
tipo: decision
id: D-101j
fecha: 2026-11-28
autor: jose
estado: vigente
tema: interfaz
---
# D-101j · El ranking es un panel sobre el menú principal
- Jose decidió (2026-11-27):
  - El ranking (CU-25) se abre con una píldora «Ranking» del menú principal, en un panel del mismo tamaño y en el mismo lugar que el de amigos.
  - Abrir uno cierra el otro, y Escape cierra los dos.
- porqué: una pantalla aparte cambia de pantalla, y `Navigator` libera los modelos de vista del menú. Eso cortaría una búsqueda de partida en curso, y el CU-09 deja seguir navegando mientras se busca.
- Claude eligió (sin aprobar), y José aprobó el código por lotes:
  - la disposición según los prototipos 2c, 13b y 13c: pestañas Global y Amigos, pestañas de modo, buscador, lista con desplazamiento, paginador y la fila propia fijada abajo;
  - las pestañas de modo dicen Clásico, Cuatro y Rápida, como en la sala privada.
- descartado: una pantalla de ranking aparte.
- dónde vive: PR Arclyne/bastion#43, rama `leaderboard`, sin fusionar (`LeaderboardPanel`, `MainMenuView`).
