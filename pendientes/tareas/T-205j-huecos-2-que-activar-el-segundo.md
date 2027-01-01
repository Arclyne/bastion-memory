---
tipo: tarea
id: T-205j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-205j · Huecos 2: que activar el segundo factor en dos equipos no deje una llave ajena
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/21-cuenta-concurrencia.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta, muy raro
- qué pasa: si en el equipo B se pulsa «Activar» mientras el equipo A confirma su activación, B ya no encuentra el paso de A como pendiente, guarda su llave y nada choca, porque la cuenta solo tiene `LastVerificationSentAt` como control de concurrencia. La cuenta queda activada con la llave de B; A lee «La verificación en dos pasos quedó activada.» y su app tiene otra llave. Cerrar B no la borra. En main no hay salida: el jugador queda fuera de su cuenta.
- qué pide el caso de uso: CU-05 FA-05 (responder «ya activado»).
- propuesta (Claude eligió, sin aprobar): que la llave y el estado del segundo factor sean token de concurrencia, o que empezar la activación revise y guarde bajo el mismo control; y que el paso recuerde para qué llave se abrió (hueco 2 de T-109j).
- código (desde `bastion/src/`): `Bastion.Server.Adapters/Persistence/Configurations/AccountConfiguration.cs:45`; `Bastion.Server.Application/Accounts/TwoFactor/TwoFactorSettingsService.cs:56-76`; `TwoFactorVerifier.cs:106-113`; `Bastion.Domain/Accounts/Account.cs:275, 290-293`; `database/09_add_two_factor_key.sql:56-58`.
- relacionado: [[T-109j-cerrar-dos-huecos-del-paso-del|T-109j]], [[T-207j-huecos-2-que-abandonar-la-activacion|T-207j]]. El código por correo (PR #120) daría una salida; revisarlo en el caso 30.
- con el PR #120 (segunda revisión, caso 27, rama del PR #120, confirmado por Fable): hay salida; el jugador entra con el código del correo y quita la app (hace falta el buzón). Baja a media si se une el PR.
- avance (2026-12-31, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#126, sin fusionar; borrar esta tarea cuando se fusione.
- hecho cuando: dos activaciones a la vez nunca dejan una llave distinta a la que el jugador confirmó
- bloqueada por: nada
