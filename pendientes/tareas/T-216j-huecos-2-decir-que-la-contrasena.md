---
tipo: tarea
id: T-216j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-216j · Huecos 2: decir que la contraseña nueva no puede llevar el correo
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/23-cuenta-limites.md`, H3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable
- qué pasa: al cambiar la contraseña en Ajustes, el cliente no conoce el correo y solo muestra tres reglas («Al menos 8 caracteres», la de variedad y «Sin tu nombre de usuario»). El servidor también rechaza una contraseña que contenga el correo; el jugador lee «La contraseña nueva no cumple las reglas. Prueba con otra.» y «Le falta algo: mira las reglas de abajo.», y ninguna regla visible falla. Nunca se nombra el correo.
- qué pide: CU-02 RN-03 (ni apodo ni correo). D-121a dejó al cliente sin el correo (Claude eligió, sin aprobar) pero no decidió el texto.
- propuesta (Claude eligió, sin aprobar): una cuarta regla visible «Sin tu correo», o que el servidor diga qué regla falló.
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/Settings/PasswordChangeViewModel.cs:242, 250, 275-279`; `PasswordChangeDialogView.cs:101-109`; `Bastion.Server.Application/Accounts/Passwords/PasswordChangeService.cs:112-118`; `Bastion.Domain/Accounts/PasswordPolicy.cs:34-37`.
- avance (2026-12-31, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#125, sin fusionar; borrar esta tarea cuando se fusione.
- hecho cuando: el jugador sabe qué regla rompió su contraseña nueva
- bloqueada por: nada
