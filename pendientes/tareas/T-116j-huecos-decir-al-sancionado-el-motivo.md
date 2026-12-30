---
tipo: tarea
id: T-116j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-116j · Huecos: decir al sancionado el motivo y hasta cuándo
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, problema común 7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: al iniciar sesión la falla no trae la fecha y un solo texto sirve para suspensión y baneo: «Tu cuenta está suspendida y no puede iniciar sesión por ahora.» En un baneo, «por ahora» es falso. El aviso con motivo y fecha solo sale si la sanción llega con el juego abierto.
- propuesta (Claude eligió, sin aprobar): suspensión, «Tu cuenta está suspendida porque varios jugadores te reportaron. Podrás volver a iniciar sesión el {fecha}.»; baneo, el texto que ya usa el aviso en vivo. Sale después de la contraseña correcta, así que no revela nada a un extraño.
- código (desde `bastion/src/`): `Bastion.Contracts/Accounts/AccountRestrictedFault.cs:8-12`; `Bastion.Client/Screens/Login/LoginViewModel.cs:399-402`.
- precisión (segunda revisión, caso 07, confirmada por Fable): el aviso de sanción depende de que el canal de avisos esté suscrito, no de que el juego esté abierto; sin canal se descarta sin guardarse (`Bastion.Server.Host/Sessions/NotificationChannelRegistry.cs:432-436`). Si el sancionado estaba reconectando, solo lee «Tu sesión terminó. Vuelve a iniciar sesión.» (`MatchConnectionViewModel.cs:308-312`) antes del rechazo al iniciar sesión.
- avance (2026-12-30, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#121, sin fusionar; borrar esta tarea cuando se fusione.
- hecho cuando: el inicio de sesión dice el motivo y la fecha o que el cierre es definitivo
- bloqueada por: nada
