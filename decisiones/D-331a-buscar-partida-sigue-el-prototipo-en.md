---
tipo: decision
id: D-331a
fecha: 2026-12-18
autor: angel
estado: vigente
tema: interfaz
---
# D-331a · Buscar partida sigue el prototipo en la cola y deshabilitado
- Angel decidió (2026-12-18): que «Buscar partida» sea fiel al tablero `m03_estados_botones` del lienzo «Bastión · Prototipos de alta fidelidad». Al buscar se ve «En la cola»: crema con borde y canto madera, cuadro blanco con un círculo de carga que gira, título «En la cola · tiempo» y la elección abajo. Si no se puede buscar por otra causa, como partida encontrada o una petición en curso, se ve gris sin canto.
- porqué: al buscar, el botón se apagaba a crema y el título, el detalle y el peón seguían en blanco, así que no se leían.
- Claude eligió (sin aprobar): el tiempo del título usa el mismo formato que el panel de búsqueda (`00:42`), no el `0:42` del prototipo, para que los dos digan lo mismo. El círculo da una vuelta por segundo. El estado gris sirve para todo lo que no es «en la cola», no solo para «sin conexión».
- Angel decidió (2026-12-19): el panel de búsqueda pasa a ser el aviso de la esquina inferior derecha del tablero `m08_buscar` (paso 3): círculo de carga, «Buscando partida», la elección con «clasificatoria», el tiempo a la derecha y «Cancelar» chico. Pegado bajo la tarjeta repetía lo mismo que el botón.
- descartado: dejar el panel bajo la tarjeta sin modalidad ni tiempo; quitar el tiempo del botón. solo los colores sin título ni círculo (opción 1); solo gris (opción 3).
- dónde vive: rama local `main-menu-icon-pills`, sin commit. `FindMatchButton`, `MatchSearchPanel`, `LoadingSpinner`, `MatchSearchViewModel.QueueTitle` e `IsSearchUnavailable`, y el estado deshabilitado configurable de `ButtonLook`.
- probado (2026-12-19): compila sin avisos y pasan las 1945 pruebas de Client. El detalle más largo mide 208 px de 216 disponibles en el aviso. No se probó en el juego. 
