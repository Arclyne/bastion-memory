---
tipo: tarea
id: T-168j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-168j · Huecos 2: reconectar cuando una jugada o las tablas fallan por la red
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/01-partida-red.md`, H1 y H2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, común
- qué pasa: si la red ya cayó y el canal de avisos todavía no lo nota, mover, poner un muro, ofrecer o responder tablas solo muestran un aviso («No se pudo enviar la jugada. Inténtalo de nuevo.», «No pudimos enviar la oferta de tablas.»). No aparece la capa de conexión perdida, no se reconecta ni se pide el estado, y el reloj sigue corriendo sin que se le diga.
- qué piden los casos de uso: CU-13 EX-02 y EX-03, CU-14 EX-03, CU-15 EX-03 y EX-04 (barra de conexión perdida y seguir en CU-19).
- propuesta (Claude eligió, sin aprobar): cuando la llamada falla por conexión, tratarla como caída del canal: capa de conexión perdida, reconexión y estado de la partida.
- código (desde `bastion/src/`): `Bastion.Client/Screens/Matches/MatchPlayViewModel.cs:633-644, 670-674`; `Matches/Connection/MatchConnectionViewModel.cs:78, 409-427`; `Matches/Draws/MatchDrawViewModel.cs:164-175, 302-313`; `Bastion.Client.Networking/Notifications/NotificationClient.cs:314-344`.
- relacionado: «notar a tiempo la caída de red en partida» (resuelta en el PR #133) (el servidor tarda en notar la caída), [[T-144j-huecos-no-decir-que-la-jugada|T-144j]] (texto de la jugada que quizá llegó), «pedir el estado de la partida tras 5 segundos sin confirmación» (resuelta en el PR #131).
- también el chat (segunda revisión, caso 39, confirmado por Fable, baja, media en partida): enviar con el canal caído y aún no notado solo marca la fila («Tu mensaje no se envió. Inténtalo de nuevo.»), sin insignia de conexión ni reconexión; el campo ya se vació. CU-20 EX-03 pide barra de conexión, envío deshabilitado y conservar el texto (`ModeratedChatViewModel.cs:76-87`; `MatchChatViewModel.cs:72, 97-108`).
- avance (2027-01-01, visto en el juego): en el PR Arclyne/bastion#131, fusionado el 2027-01-02, si no llega el aviso de la propia jugada, el juego se reconecta ([[D-389j-el-juego-pregunta-al-servidor-cuando|D-389j]]). Si la jugada no pudo salir, solo se ve el aviso. Faltan las tablas y el chat.
- avance (2027-01-02, visto en el juego): ofrecer tablas, contestarlas o abandonar sin respuesta ya pregunta al servidor, en el PR Arclyne/bastion#132, fusionado el 2027-01-02 ([[D-394j-el-final-de-una-partida-siempre|D-394j]]). Falta el chat de la partida.
- hecho cuando: una jugada, un muro o unas tablas que fallan por conexión llevan a la reconexión con el tablero al día
- bloqueada por: nada
