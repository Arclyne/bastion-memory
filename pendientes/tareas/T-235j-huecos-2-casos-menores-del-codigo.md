---
tipo: tarea
id: T-235j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-235j · Huecos 2: casos menores del código por correo
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/27-correo-red-repeticiones-concurrencia.md`, H3 y H4); un agente lo encontró y Fable lo confirmó leyendo la rama del PR #120 (`email-second-factor-code`, sin unir); no se probó en el juego.
- gravedad: baja
- quien pide su primer código dentro del minuto de otro envío (por ejemplo, de otra persona con su contraseña) lee «Espera {0} s para pedir otro código.» sin haber pedido ninguno; un choque de guardado también responde «espera» sin enviar nada (`Bastion.Server.Application/Accounts/TwoFactor/TwoFactorVerifier.cs:237-258`).
- al pasar a modo app la tarjeta encoge; si queda centrada (no comprobado en Gum), un doble clic en «Mejor usar mi app» puede caer en «Volver al inicio de sesión», que abandona sin confirmar, o en «Enviar un código a mi correo»; en Ajustes, en «Cancelar» (`Bastion.Client/Screens/Login/LoginCodeView.cs:40-55, 191-202`; `TwoFactorSettingsDialogView.cs:99-117, 170-180`). Mismo patrón que «que cerrar un diálogo de la partida no mueva el peón» (resuelta en el PR #131) y «que un doble clic no cree la cuenta sin revisión» (resuelta en el PR #123).
- otra causa común (segunda revisión, caso 28, rama del PR #120, confirmado por Fable, baja): el minuto de espera es de la cuenta, así que pedir el correo en Ajustes antes de 60 s del envío del inicio de sesión, o al «empezar de nuevo», da «Espera {0} s para pedir otro código.» sin haber pedido otro (`TwoFactorSettingsViewModel.cs:514, 570`).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada. El PR Arclyne/bastion#120 ya está en main
