---
tipo: tarea
id: T-262j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-262j · Huecos 2: limpiar los enlaces al abrir la tarjeta de otro jugador
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/47-perfil-red-repeticiones.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media (común que se vean un instante; poco probable que se queden)
- qué pasa: al abrir la tarjeta de perfil de B después de la de A, la tarjeta reinicia apodo, icono, foto y acciones, pero no los enlaces, ni siquiera al cerrarla. Se ven un instante los enlaces de A con el apodo de B, y si la carga de B falla se quedan junto a «Este jugador ya no está disponible.» o «No pudimos cargar el perfil. Inténtalo de nuevo en un momento.»; el clic sigue vivo y abre la dirección de A (el diálogo sí muestra la dirección antes de abrir). Contradice CU-08 FA-03 paso 3 y POST-03.
- propuesta (Claude eligió, sin aprobar): limpiar los enlaces en `OpenFor` y en `Close`, y mostrar la fila solo cuando el perfil cargó.
- código (desde `bastion/src/Bastion.Client/Screens/MainMenu/`): `Profile/PlayerCardViewModel.cs:213-219, 233-237, 414-420`; `Profile/PlayerCardView.cs:145, 198`.
- avance (2026-12-31, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#128, sin fusionar; borrar esta tarea cuando se fusione.
- hecho cuando: la tarjeta de un jugador nunca muestra datos de otro
- bloqueada por: nada
