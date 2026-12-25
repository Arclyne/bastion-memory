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
- hecho cuando: todas las pantallas tratan igual la sesión terminada y en partida el jugador sabe cómo volver
- bloqueada por: [[Q-31j-huecos-si-la-sesion-de-24|Q-31j]]
