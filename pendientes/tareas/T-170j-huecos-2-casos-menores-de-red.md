---
tipo: tarea
id: T-170j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-170j · Huecos 2: casos menores de red en la partida
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/01-partida-red.md`, H3, H4, H6 y H7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- abandonar sin conexión deja al jugador en la partida con «No se pudo cerrar la partida. Inténtalo de nuevo.»; CU-17 EX-02 y EX-03 dicen que sale igual (`Bastion.Client/Screens/Matches/Abandonment/MatchAbandonmentViewModel.cs:331-342, 350-354`).
- bajo la capa «Conexión perdida», los botones de tablas y de abandonar no miran la conexión; si Gum deja pasar el clic no se comprobó (`Matches/Draws/MatchDrawViewModel.cs:107`; `Matches/MatchView.cs:68, 72, 248-249`). Pide prueba en el juego.
- si la respuesta de «ofrecer tablas» llega después del rechazo o de la caducidad, el botón se queda en «Tablas ofrecidas» y deshabilitado el resto de la partida (`MatchDrawViewModel.cs:149-150, 361-372, 392-398`).
- una jugada enviada justo cuando la partida terminó cambia «Ganó {0}» por «Partida terminada» en la píldora de turno; el diálogo de fin ya salió con el resultado (`MatchPlayViewModel.cs:623-627`; `MatchViewModel.cs:204-208`).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
