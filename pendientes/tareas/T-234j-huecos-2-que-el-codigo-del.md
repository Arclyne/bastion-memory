---
tipo: tarea
id: T-234j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-234j · Huecos 2: que el código del correo se pueda escribir si se pierde la respuesta
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/27-correo-red-repeticiones-concurrencia.md`, H2); un agente lo encontró y Fable lo confirmó leyendo la rama del PR #120 (`email-second-factor-code`, sin unir); no se probó en el juego.
- gravedad: media, poco probable
- qué pasa: si se pierde la respuesta a «Enviar un código a mi correo», el servidor ya envió el correo, pero el cliente muestra «Algo salió mal. Vuelve a intentarlo.» y sigue esperando el código de la app. El segundo clic dentro del minuto da «Espera {0} s para pedir otro código.» y no cambia de modo, porque solo vuelve al correo si esa pantalla ya recibió un código. El código que llegó se verifica como código de la app y gasta un intento: «Ese código no es el correcto. Revísalo en tu app.». La única salida es esperar y pedir otro, que invalida el recibido. Igual en Ajustes.
- propuesta (Claude eligió, sin aprobar): que la respuesta «Espera» también pase la pantalla a modo correo (el servidor ya sabe que hay un código por correo vigente), o que el servidor acepte en el paso cualquiera de los dos códigos.
- código (desde `wt-correo/src/`): `Bastion.Client/Screens/TwoFactorCodeEntry.cs:65-76`; `Bastion.Client/Screens/Login/LoginCodeViewModel.cs:308-312`; `Bastion.Server.Application/Accounts/TwoFactor/TwoFactorVerifier.cs:97-101, 131-134`; `Bastion.Client/Screens/MainMenu/Security/TwoFactorSettingsViewModel.cs:451-455, 511-518, 568-577`.
- relacionado: [[T-200j-huecos-2-aclarar-el-codigo-de|T-200j]] (lo mismo al verificar).
- otra causa (segunda revisión, caso 28, rama del PR #120, confirmado por Fable, media, muy raro): si el correo sale pero falla el guardado de la bitácora, el jugador lee «Algo salió mal.» y sigue en modo app aunque el código le llegó; falta la fila que pide D-332j (`TwoFactorVerifier.cs:131-134, 145, 346-351`).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: al volver a pedirlo, la pantalla cambia a la del correo. Falta: reconocer el código si el correo salió y falló el guardado.
- hecho cuando: con la respuesta del envío perdida, el jugador puede escribir el código que le llegó
- bloqueada por: nada. El PR Arclyne/bastion#120 ya está en main
