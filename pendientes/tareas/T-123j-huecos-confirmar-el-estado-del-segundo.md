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
- hecho cuando: la pantalla muestra el estado real del segundo factor después de un tiempo agotado
- bloqueada por: nada
