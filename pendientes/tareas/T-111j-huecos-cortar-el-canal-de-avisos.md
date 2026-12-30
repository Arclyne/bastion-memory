---
tipo: tarea
id: T-111j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-111j · Huecos: cortar el canal de avisos al cerrar una sesión
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, problema común 2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: al cambiar la contraseña, las otras sesiones se cierran en la base, pero su canal de avisos sigue abierto y los avisos van por cuenta. Si el otro equipo fue el último en entrar, sigue leyendo mensajes privados, solicitudes, invitaciones y jugadas, y el dueño no recibe nada. El texto dice «Listo, cambiaste tu contraseña. Cerramos las demás sesiones que tenías abiertas.»
- propuesta (Claude eligió, sin aprobar): al cerrar una sesión (contraseña, bloqueo, sanción, vencimiento) el servidor corta su canal; ese equipo vuelve al inicio con «Tu sesión terminó» y el que conserva la sesión se vuelve a suscribir.
- código (desde `bastion/src/`): `Bastion.Server.Application/Accounts/Passwords/PasswordChangeService.cs:58-60, 159-164`; `Bastion.Server.Host/Sessions/NotificationChannelRegistry.cs:432-436`.
- relacionado: T-20j (cerrar sesiones al bloquear), T-37a.
- más (segunda revisión, caso 42, confirmado por Fable, media en lo social): al vencer las 24 h no corre nada (el vencimiento es solo una comparación y `KeepAlive` está vacío), así que el equipo sigue recibiendo el chat general y los privados, y sus amigos lo ven «Conectado», mientras el menú siga abierto (`Bastion.Server.Host/Sessions/SessionService.cs:41-59`; `NotificationChannelRegistry.cs:106-108, 117-145, 432-468`; `Bastion.Domain/Sessions/Session.cs:18, 54-57`).
- avance (2026-12-30, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#122, sin fusionar; borrar esta tarea cuando se fusione. El corte por una sanción solo lo cubren pruebas.
- hecho cuando: una sesión cerrada ya no recibe avisos; probado cambiando la contraseña con dos equipos
- bloqueada por: nada
