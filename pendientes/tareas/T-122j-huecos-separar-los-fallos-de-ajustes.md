---
tipo: tarea
id: T-122j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-122j · Huecos: separar los fallos de Ajustes del bloqueo de la cuenta
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: los fallos del inicio de sesión y los de «contraseña actual» en Ajustes suman en el mismo contador, y acertar en Ajustes no lo reinicia. Dos fallos de otra persona más un error del dueño bloquean la cuenta y cierran todas sus sesiones, también una partida abierta en otro equipo. Al tercer error solo dice «Tu sesión terminó.»; el servidor manda los minutos y el cliente no los usa.
- propuesta (Claude eligió, sin aprobar): reiniciar el contador cuando el dueño acierta con la sesión abierta; antes del último intento, «La contraseña actual no es correcta. Si fallas otra vez, la cuenta se bloquea unos minutos y se cierran tus sesiones.»; al bloquear, «Escribiste mal tu contraseña varias veces. Por seguridad cerramos tu sesión; podrás entrar de nuevo en {minutos} minutos.»
- código (desde `bastion/src/`): `Bastion.Server.Application/Accounts/Passwords/PasswordChangeService.cs:91-99`; `Bastion.Client/Screens/MainMenu/Settings/PasswordChangeViewModel.cs:199-203`.
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: al bloquearse desde Ajustes, el inicio dice que la cuenta quedó bloqueada. Falta: el contador sigue compartido y acertar en Ajustes no lo reinicia.
- avance (2026-12-31, cotejado leyendo el código): con el PR Arclyne/bastion#125, fusionado el 2027-01-02, acertar en Ajustes borra los errores ([[D-358j-el-cambio-de-contrasena-se-guarda|D-358j]]). Queda que dos fallos de otra persona más uno del dueño todavía bloquean.
- hecho cuando: un error del dueño en Ajustes no completa el bloqueo que empezó otra persona, y el aviso dice cuánto esperar
- bloqueada por: nada
