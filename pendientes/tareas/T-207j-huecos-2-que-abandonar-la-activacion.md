---
tipo: tarea
id: T-207j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-207j · Huecos 2: que abandonar la activación no borre la llave de otro paso
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/21-cuenta-concurrencia.md`, H2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable
- qué pasa: cerrar o cancelar el diálogo de activación borra la llave pendiente aunque el paso de quien abandona ya no esté pendiente. Si otro equipo (o una activación más nueva en el mismo equipo) está usando esa llave, al confirmar falla con `InvalidOperationException` no atrapada y lee «Algo salió mal. Vuelve a intentarlo.» en cada reintento. Salida: cancelar y empezar de nuevo.
- propuesta (Claude eligió, sin aprobar): borrar la llave solo si el paso que abandona sigue siendo el pendiente; traducir la llave faltante a un texto que pida empezar de nuevo.
- código (desde `bastion/src/`): `Bastion.Server.Application/Accounts/TwoFactor/TwoFactorSettingsService.cs:79-90, 192-198`; `Bastion.Domain/Accounts/Account.cs:288-310`; `TwoFactorVerifier.cs:87`; `Bastion.Server.Host/Accounts/TwoFactorService.cs:104-139`; `Bastion.Client/Screens/MainMenu/Security/TwoFactorSettingsViewModel.cs:268-299, 350-354, 484-506`.
- relacionado: [[T-205j-huecos-2-que-activar-el-segundo|T-205j]].
- también en un solo equipo (segunda revisión, caso 20, confirmado por Fable, media-baja, muy raro): el abandono es de una vía y sale por su propio canal sin orden garantizado (`TwoFactorSettingsViewModel.cs:484-493`; `Bastion.Client.Networking/Channels/ServiceChannel.cs:34-40`), así que un abandono tardío puede borrar la llave de una activación más nueva.
- avance (2026-12-31, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#126, sin fusionar; borrar esta tarea cuando se fusione.
- hecho cuando: abandonar un paso viejo nunca rompe el paso vigente
- bloqueada por: nada
