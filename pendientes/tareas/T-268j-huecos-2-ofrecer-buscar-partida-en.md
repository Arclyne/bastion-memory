---
tipo: tarea
id: T-268j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-268j · Huecos 2: ofrecer Buscar partida en la fila propia sin clasificar
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/48-perfil-limites.md`, H6); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media (el jugador no sabe cómo salir de «sin clasificar»)
- qué pasa: en el ranking, la fila propia sin clasificar solo dice «Sin clasificar · faltan {0} partidas»; no hay ninguna acción para buscar partida, como pide CU-25 FA-02 paso 2. Las filas del historial tampoco se abren (CU-26 FA-04), ya anotado en [[T-40a-pendientes-menores-del-historial-de-partidas|T-40a]].
- propuesta (Claude eligió, sin aprobar): un botón «Buscar partida» en esa fila que lleve a la búsqueda del modo de la pestaña.
- código (desde `bastion/src/Bastion.Client/Screens/MainMenu/`): `Leaderboard/LeaderboardRowViewModel.cs:110-123`.
- hecho cuando: la fila sin clasificar lleva a buscar partida, o CU-25 se corrige si el equipo decide no hacerlo
- bloqueada por: nada
