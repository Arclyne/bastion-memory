---
tipo: tarea
id: T-123j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-123j · Huecos: confirmar el estado del segundo factor tras una respuesta perdida
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: el servidor guarda la activación y la respuesta se pierde. El jugador lee «Algo salió mal. Vuelve a intentarlo.», luego «Se acabó el tiempo. Empieza de nuevo.» junto a «Desactivada: inicias sesión solo con tu contraseña.»; si pulsa Activar otra vez, «Ya se había cambiado desde otro dispositivo.» Si borra la entrada de su app, no podrá entrar.
- propuesta (Claude eligió, sin aprobar): volver a leer el estado antes de mostrar nada. Si cambió, «La verificación en dos pasos quedó activada. No borres Bastion de tu app.»; si no se puede leer, «No pudimos confirmar el cambio. Cierra y abre Ajustes para ver cómo quedó; no borres Bastion de tu app hasta comprobarlo.»
- código (desde `bastion/src/`): `Bastion.Server.Application/Accounts/TwoFactor/TwoFactorSettingsService.cs:73-76, 177-183`; `Bastion.Client/Screens/MainMenu/Security/TwoFactorSettingsViewModel.cs:204-215, 345-349`.
- relacionado: T-100j (el PR #120 toca estas pantallas; conviene hacerlo después de fusionarlo).
- otra causa (segunda revisión, caso 22, confirmado por Fable, media): si la lectura del estado falla al abrir Ajustes, la pantalla muestra «Desactivada» con «Activar» habilitado junto a «Algo salió mal. Vuelve a intentarlo.», sin botón para reintentar la lectura; al pulsar «Activar» dice «Ya se había cambiado desde otro dispositivo.» (falso) y corrige a «Activada» (`TwoFactorSettingsViewModel.cs:204-215, 340-354, 377-381, 465-470`). La propuesta de esta tarea sirve si cubre también la lectura inicial.
- también al desactivar con el correo, en el PR #120 (segunda revisión, caso 27, rama del PR #120, confirmado por Fable, media, poco probable): la baja se guarda y el aviso se envía en la misma llamada (hasta 10 s); con la respuesta perdida el jugador lee «Algo salió mal.», luego «Se acabó el tiempo. Empieza de nuevo.» con «Activada», y al pulsar Desactivar «Ya se había cambiado desde otro dispositivo.», mientras el correo dice que se desactivó (`wt-correo/src/Bastion.Server.Application/Accounts/TwoFactor/TwoFactorSettingsService.cs:208-227`). Releer el estado al fallar lo resuelve.
- empeora con el PR #120 (segunda revisión, caso 30, rama del PR #120, confirmado por Fable, media, poco probable): la baja se guarda y el aviso por correo sale en la misma llamada, hasta 10 s, también al quitar con la app; con un corte de red la pantalla dice «Algo salió mal», «Se acabó el tiempo» con «Activada» o «Ya se había cambiado desde otro dispositivo», mientras el correo dice que se quitó (`TwoFactorSettingsService.cs:122, 210-227`; `SmtpVerificationEmailSender.cs:15, 109`). Mandar el aviso después de responder lo resolvería.
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, sin fusionar: si se pierde la respuesta, Ajustes vuelve a leer el estado real. Falta: si falla la lectura al abrir Ajustes, dice «Desactivada» sin reintentar.
- avance (2026-12-31, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#126, sin fusionar; borrar esta tarea cuando se fusione.
- hecho cuando: la pantalla muestra el estado real del segundo factor después de un tiempo agotado
- bloqueada por: nada
