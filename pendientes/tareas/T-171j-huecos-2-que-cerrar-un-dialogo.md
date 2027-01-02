---
tipo: tarea
id: T-171j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-171j · Huecos 2: que cerrar un diálogo de la partida no mueva el peón
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/02-partida-repeticiones.md`, H1 y el nuevo de Fable); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable
- qué pasa: un diálogo de la partida (confirmar abandono, «Volver a la partida» y los demás de `MatchView`) se quita en el primer clic. El segundo clic de un doble clic llega al tablero 3D, porque el juego solo lo descarta si cae sobre un control de Gum. Si el peón estaba elegido y la casilla bajo el botón es alcanzable, sale una jugada que el jugador no pidió; en una clasificatoria el servidor la acepta.
- qué pide el caso de uso: CU-17 no lo dice; CU-13 supone que la jugada es la que elige el jugador.
- propuesta (Claude eligió, sin aprobar): ignorar el clic del tablero en el mismo cuadro en que se cerró un diálogo, o soltar el peón elegido al abrir un diálogo.
- código (desde `bastion/src/`): `Bastion.Client/BastionGame.cs:267-289`; `Platform/ScreenHost.cs:65-70`; `Screens/Matches/Abandonment/MatchAbandonmentViewModel.cs:147-157`; `Screens/Matches/MatchPlayViewModel.cs:152-158, 557-560`; `Screens/Matches/MatchView.cs:73-80`.
- otro lugar (segunda revisión, caso 20, confirmado por Fable, baja): `Bastion.Client/Platform/ScreenHost.cs:38-53, 65-70` quita pantalla y diálogos en el mismo clic y no descarta el siguiente; en cuenta el segundo clic solo puede abrir «¿Cerrar sesión?», marcar campos vacíos, caer en la espera del reenvío o volver al inicio de sesión. Un arreglo común en `ScreenHost` cubriría también este caso; el doble clic del registro es [[T-209j-huecos-2-que-un-doble-clic|T-209j]].
- avance (2027-01-01): resuelta en la rama local `match-board-input` de Jose, sin subir ([[D-387j-el-tablero-no-recibe-clics-ni|D-387j]]). En el juego se vio con un muro por colocar; falta verlo con el peón elegido. Borrar esta tarea cuando se fusione.
- hecho cuando: ningún clic que cierra un diálogo llega al tablero; comprobado en el juego
- bloqueada por: nada
