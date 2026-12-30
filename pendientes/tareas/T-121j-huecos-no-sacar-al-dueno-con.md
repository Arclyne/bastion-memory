---
tipo: tarea
id: T-121j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-121j · Huecos: no sacar al dueño con la cuenta ya bloqueada
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: si otra persona ya bloqueó la cuenta y el dueño intenta cambiar la contraseña, el cliente trata cualquier bloqueo como fin de sesión y lo saca, aunque el servidor no cerró su sesión. El diálogo del segundo factor, con la misma respuesta, sí lo deja dentro.
- propuesta (Claude eligió, sin aprobar): que el servidor distinga «ya estaba bloqueada» de «te acabas de bloquear», y que el cliente solo saque en el segundo caso.
- código (desde `bastion/src/`): `Bastion.Server.Application/Accounts/Passwords/PasswordChangeService.cs:74-78`; `Bastion.Client/Screens/MainMenu/Settings/PasswordChangeViewModel.cs:199-203, 297-301`.
- avance (2026-12-30, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#122, sin fusionar; borrar esta tarea cuando se fusione.
- hecho cuando: el dueño con la sesión abierta sigue dentro cuando la cuenta ya estaba bloqueada
- bloqueada por: nada
