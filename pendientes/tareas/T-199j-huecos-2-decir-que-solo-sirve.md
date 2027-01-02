---
tipo: tarea
id: T-199j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-199j · Huecos 2: decir que solo sirve el último código de verificación
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/19-cuenta-red.md`, H1 y el hallazgo nuevo de Fable); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, común (pasa sin cortes de red)
- qué pasa: al reenviar el código del registro, el anterior se invalida, pero el aviso solo dice «Te enviamos un código nuevo.» y los dos correos llevan el mismo asunto y cuerpo. Si el jugador escribe el código del primer correo, cada intento cuenta contra el nuevo; al tercero queda invalidado y hasta el bueno da «El código no es válido. Revísalo o pide otro.», mientras reenviar dice «Espera {0} s para pedir otro código.» hasta 5 minutos. Si se pierde la respuesta del reenvío, el código ya cambió y el correo ya salió, pero el diálogo dice «Se perdió la conexión / Vuelve a intentarlo más tarde.».
- qué pide el caso de uso: CU-02 FA-13 y FA-15 (no piden avisarlo, pero tampoco cubren el código viejo).
- propuesta (Claude eligió, sin aprobar): que el aviso y el correo digan que el código anterior ya no sirve, y que un código viejo no gaste intentos del nuevo.
- código (desde `bastion/src/`): `Bastion.Server.Application/Registrations/AccountRegistrationService.cs:455-464, 478-483, 502-515`; `Bastion.Domain/Accounts/VerificationCode.cs:84-96`; `VerificationCodePolicy.cs:14`; `Bastion.Server.Adapters/Mail/VerificationEmailTexts*.resx`; `Bastion.Client/Screens/Registration/EmailVerificationViewModel.cs:339-345`.
- ampliación (segunda revisión, caso 20, confirmado por Fable, media): si el correo del reenvío falla, el código anterior ya quedó invalidado y solo se revierte la fecha; el jugador lee «No pudimos enviar el código. Inténtalo de nuevo.» y el código que sí tenía ya no sirve. Con el correo caído, cada clic en «Reenviar código» genera e invalida otro código, sin límite (`AccountRegistrationService.cs:159-175`; `EmailVerificationViewModel.cs:357-367`). CU-02 FA-13 y EX-06 piden ese orden; RN-11 pide un código vigente.
- en el PR #120 (segunda revisión, caso 27, rama del PR #120, confirmado por Fable, media, común): lo mismo con los correos de inicio de sesión y de quitar la app. El correo promete «Sirve una sola vez, mientras esté abierta la pantalla del código en el juego.» pero pedir otro invalida el anterior, y el aviso solo dice «Te enviamos un código nuevo.»; cada código viejo gasta un intento del paso. Volver de la app al correo pasado el minuto manda otro correo sin avisar; si el reenvío falla, el anterior ya quedó invalidado (`wt-correo/src/Bastion.Server.Application/Accounts/TwoFactor/TwoFactorVerifier.cs:131-141, 261-268, 283-288`; `VerificationEmailTexts*.resx:25-38`).
- empeora con el PR #120 (segunda revisión, caso 30, rama del PR #120, confirmado por Fable): se extiende a entrar y quitar; pedir otro código invalida el anterior antes de enviar, si el envío falla solo se anula el nuevo, y el código viejo gasta intentos y al agotarlos suma un fallo a la cuenta (`TwoFactorVerifier.cs:162-163, 261-268, 283-288, 329-330`).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#123, fusionado el 2027-01-02: en el registro, la pantalla y el correo dicen que solo sirve el último código, y uno fallido no pierde el anterior ([[D-353j-el-codigo-nuevo-del-registro-se|D-353j]]). Falta: el segundo factor, y que el código viejo gasta intentos del nuevo.
- hecho cuando: el jugador sabe qué código usar y un código viejo no bloquea el nuevo
- bloqueada por: nada
