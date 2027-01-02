---
tipo: decision
id: D-330a
fecha: 2026-12-18
autor: angel
estado: vigente
tema: interfaz
---
# D-330a · Los botones de la barra superior del menú son iconos con el nombre al pasar el cursor
- Angel decidió (2026-12-18): cambiar Ranking, Chat, Amigos y Ajustes de píldoras con texto a botones con icono minimalista, y que el nombre aparezca al pasar el cursor. La píldora «Salir» del invitado no cambia.
- porqué: la barra de cuatro píldoras con texto ocupaba mucho ancho; un icono por botón la deja más limpia.
- Angel decidió (2026-12-21): los iconos son de Feather Icons (licencia MIT), el set que ya usa el prototipo: `award` (medalla) para Ranking, `message-circle` para Chat, `users` para Amigos y `settings` para Ajustes, con trazo 2.2 y `Palette.Body`. El aviso de licencia va en `Content/Icons/LICENSE-feather.txt`.
- Claude eligió (sin aprobar): botones redondos de `ScreenMetrics.MenuPillHeight`; el nombre en una etiqueta oscura bajo el botón, dibujada sobre los paneles.
- descartado: dibujar los iconos en código (no sigue el patrón de `IconCatalog`); los iconos que dibujó Claude a mano (no combinaban con el prototipo).
- dónde vive: rama local `main-menu-icon-pills`, sin commit. `IconPillButton`, `HoverHint`, `IconCatalog` y `MainMenuView`.
- probado (2026-12-18): compila sin avisos y pasan las 1940 pruebas de Client. No se probó en el juego: falta ver los botones, el nombre al pasar el cursor y los contadores de Amigos y Chat. 
