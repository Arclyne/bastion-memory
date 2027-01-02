---
tipo: tarea
id: T-245j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-245j · Huecos 2: explicar el correo caído y ofrecer la app
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/28-correo-caidas-limites-sesion.md`, H1); un agente lo encontró y Fable lo confirmó leyendo la rama del PR #120 (`email-second-factor-code`, sin unir); no se probó en el juego.
- gravedad: media, poco probable (alta para quien perdió la app mientras dure la caída: no puede entrar)
- qué pasa: si el correo del juego no sale, el jugador lee «No pudimos enviar el código. Inténtalo de nuevo.», que no dice que falla el correo del juego ni ofrece usar la app. Puede reintentar sin tope (el fallo revierte la fecha de envío), cada intento tarda hasta 10 s y a los 5 min sale «Se acabó el tiempo. Empieza de nuevo.». CU-01 EX-06 pide un mensaje de error (y reintentos del servidor, que es [[T-204j-huecos-2-casos-menores-de-caidas|T-204j]]).
- además, modo carpeta: el instalador de la máquina virtual ofrece guardar los correos en una carpeta y el arranque pone el entorno en Development, así que el servidor puede quedar sin enviar correos; el jugador lee «Te enviamos un código al correo de tu cuenta.» y no llega nada.
- propuesta (Claude eligió, sin aprobar): «No pudimos enviar el correo en este momento. Usa tu app o vuelve a intentarlo en unos minutos.»; y que el arranque de la máquina virtual avise o se niegue si el correo está en modo carpeta.
- código (desde `wt-correo/src/`): `Bastion.Client/Screens/TwoFactorCodeEntry.cs:53-63`; `Bastion.Server.Application/Accounts/TwoFactor/TwoFactorVerifier.cs:66, 136-141, 199-203, 286`; `Bastion.Server.Host/Program.cs:115-124`; `bastion2.0/servidor-vm/1-configurar.ps1:253-262` y `4-iniciar-servidor.ps1:22-23`.
- más (segunda revisión, caso 29, rama del PR #120, confirmado por Fable, baja): en modo carpeta la bitácora de accesos guarda «enviado» aunque nada llegue a un buzón (`FolderVerificationEmailSender.cs:29-52`; `TwoFactorVerifier.cs:144-146`).
- hecho cuando: con el correo caído el jugador sabe qué pasa y qué hacer, y el servidor de la máquina virtual no puede quedar en modo carpeta sin avisar
- bloqueada por: nada. El PR Arclyne/bastion#120 ya está en main
