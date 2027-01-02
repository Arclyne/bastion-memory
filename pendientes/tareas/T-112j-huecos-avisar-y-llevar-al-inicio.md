---
tipo: tarea
id: T-112j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-112j · Huecos: avisar y llevar al inicio cuando la sesión termina
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, problema común 3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: la sesión dura 24 h fijas y también se cierra si alguien cambia la contraseña o escribe mal tres veces la contraseña actual en otro equipo. En partida cada jugada dice «No se pudo enviar la jugada. Inténtalo de nuevo.», abandonar dice «No se pudo cerrar la partida. Inténtalo de nuevo.», el canal sigue vivo (no aplica la regla de desconexión) y el jugador pierde por tiempo con elo. En el menú cada pantalla dice otra cosa (chat, amigos, salas, búsqueda, segundo factor, reporte) y casi ninguna lo lleva al inicio de sesión.
- propuesta (Claude eligió, sin aprobar): según la pregunta; en partida, «Tu sesión terminó. Inicia sesión otra vez para volver a la partida; tu reloj sigue corriendo.»
- código (desde `bastion/src/`): `Bastion.Domain/Sessions/Session.cs:7, 18, 54-57`; `Bastion.Client/Screens/Matches/MatchPlayViewModel.cs:628-632`; `Bastion.Client/Screens/Matches/Abandonment/MatchAbandonmentViewModel.cs:326-330`; `Bastion.Server.Application/Matches/Clock/MatchClockService.cs:76-91`.
- relacionado: T-28j (solo el reporte).
- más pantallas (segunda revisión, caso 42, confirmado por Fable): las 11 capturas sociales solo ponen su propio texto y ninguna lleva al inicio, contra CU-20 FA-02, CU-21 FA-04 y CU-24 FA-02: `Screens/MainMenu/Chat/ModeratedChatViewModel.cs:71-75`, `Friends/Requests/FriendRequestsViewModel.cs:149-153, 341-345`, `Friends/Search/AddFriendViewModel.cs:99-103, 144-148`, `Friends/Roster/FriendActionsViewModel.cs:181-185`, `Friends/FriendsPanelViewModel.cs:285-289`, `Chat/PrivateChat/PrivateConversationViewModel.cs:203-207, 306-311`, `Chat/LobbyChat/LobbyChatViewModel.cs:130-134`, `Chat/ChatTabViewModel.cs:142-146`. Textos: «Tu mensaje no se envió. Inténtalo de nuevo.», «No se pudieron cargar tus solicitudes.», «No se pudo responder la solicitud. Vuelve a intentarlo.», «No se pudo buscar. Vuelve a intentarlo.», «No se pudo enviar la solicitud. Vuelve a intentarlo.», «No se pudo eliminar. Vuelve a intentarlo.», «No se pudo cargar tu lista.», «No se pudo cargar el chat.».
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: una sesión terminada lleva al inicio desde cualquier pantalla. Falta: decir que la partida y el reloj siguen.
- avance (2027-01-01, visto en el juego): en el PR Arclyne/bastion#131, fusionado el 2027-01-02, mover o colocar un muro con la sesión terminada lleva al inicio ([[D-388j-mover-con-la-sesion-terminada-lleva|D-388j]]). En la partida faltan las tablas, el abandono y el chat.
- avance (2027-01-02, visto en el juego): en el PR Arclyne/bastion#132, fusionado el 2027-01-02, ofrecer tablas y abandonar con la sesión terminada llevan al inicio ([[D-394j-el-final-de-una-partida-siempre|D-394j]]), y al entrar de nuevo se vuelve a la partida. Faltan el chat de la partida y decir que el reloj sigue.
- hecho cuando: todas las pantallas tratan igual la sesión terminada y en partida el jugador sabe cómo volver
- bloqueada por: [[Q-31j-huecos-si-la-sesion-de-24|Q-31j]]
