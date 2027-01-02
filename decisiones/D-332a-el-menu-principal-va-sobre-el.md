---
tipo: decision
id: D-332a
fecha: 2026-12-21
autor: angel
estado: vigente
tema: interfaz
---
# D-332a · El menú principal va sobre el tablero 3D quieto
- sobre: `MainMenuView`, `EntranceScene`, `BastionGame`; sigue a D-252a (fondo en vivo del inicio de sesión).
- Angel decidió (2026-12-21): el menú principal lleva de fondo el tablero de `EntranceScene`, como la lámina m01 del lienzo de alta fidelidad: de frente, centrado, sin piezas flotando y sin mover la cámara (nota m07: «el menú es un fondo quieto»). Eligió la opción A: los peones se mueven en la escena compartida (rojo a columna 4 fila 1, verde a columna 3 fila 7) para que la tablilla tape al rival y deje ver el tuyo, y el inicio de sesión muestra la misma partida.
- porqué: el prototipo lo pide y el menú era solo crema.
- Claude eligió (sin aprobar):
  - `ScreenView.Backdrop` con el enum `SceneBackdrop` (`None`, `Entrance`, `MainMenu`) en lugar de un segundo `bool`;
  - el velo (`MenuBackdrop`): crema arriba hasta el 18 % y sombra café desde el 80 %; sin el degradado radial del centro, porque la tablilla lo tapa;
  - la cámara fija (`EntranceScene.StillCamera…`) ajustada con capturas del juego contra la imagen de m01;
  - sin el vuelo de cámara de 700 ms entre el inicio de sesión y el menú.
- descartado: opción B, casillas propias para el menú (los peones saltarían del inicio de sesión al menú).
- dónde vive: PR Arclyne/bastion#119 (rama `main-menu-board-backdrop`), sin unir. Compiló sin avisos y pasaron 4,374 pruebas. Visto en el juego el menú de invitado con la cámara anterior (13.5 / 9.75); sin ver la cámara final (14 / 10.1, mira a +0.25), el menú de un jugador registrado ni otros tamaños de ventana.
- pendiente aparte: los muros no son crema con borde de color como en m01 y la cara del peón hacia la cámara queda oscura.
