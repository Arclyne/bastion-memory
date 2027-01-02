---
tipo: tarea
id: T-247j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-247j · Huecos 2: casos menores del correo caído o tardío
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/28-correo-caidas-limites-sesion.md`, H4 y el hallazgo nuevo de Fable); un agente lo encontró y Fable lo confirmó leyendo la rama del PR #120 (`email-second-factor-code`, sin unir); no se probó en el juego.
- gravedad: baja (baja-media el primero)
- el correo puede salir con segundos de vida, porque el código hereda el vencimiento del paso ([[D-335j-el-codigo-por-correo-vence-con|D-335j]]), y el correo no da plazo; ese envío tardío deja el minuto de espera para el paso siguiente (`Bastion.Domain/.../VerificationCode.cs:71-84`; `Bastion.Server.Application/Accounts/TwoFactor/TwoFactorVerifier.cs:263`).
- al quitar la app con el correo caído, el aviso de seguridad al dueño se pierde sin reintento; solo queda una línea en la bitácora del servidor (`TwoFactorSettingsService.cs:208-227`).
- el aviso de que se quitó el segundo factor no dice si fue con la app o con el correo (la bitácora sí lo distingue; CU-06 RN-06 solo pide avisar) (segunda revisión, caso 29, rama del PR #120, confirmado por Fable; `VerificationEmailTexts.es-MX.resx:45-53`).
- un código del correo vencido o inexistente responde «Ese código no es el correcto. Revisa el correo que te enviamos.» y gasta un intento (segunda revisión, caso 29, rama del PR #120, confirmado por Fable; `TwoFactorVerifier.cs:160-165, 305-317`).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada. El PR Arclyne/bastion#120 ya está en main
