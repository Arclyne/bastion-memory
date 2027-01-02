---
tipo: tarea
id: T-261j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-261j · Huecos 2: decir que el correo es la otra llave del segundo factor
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/29-correo-factores-sanciones-tipo-salidas-idioma.md`, H2); un agente lo encontró y Fable lo confirmó leyendo la rama del PR #120 (`email-second-factor-code`, sin unir); no se probó en el juego.
- gravedad: media, muy raro (alta para quien pierde la app y el acceso a su correo)
- qué pasa: el estado del segundo factor dice «Activada: al iniciar sesión también te pedimos un código de tu aplicación.» y ningún texto menciona el correo como la otra llave hasta el momento de usarlo. No existe forma de cambiar el correo de la cuenta, así que quien pierde la app y el buzón no tiene salida y nada se lo advierte. Además el estado afirma que se pide la app, cuando contraseña y buzón bastan (riesgo aceptado en [[D-330j-el-codigo-por-correo-tiene-el|D-330j]], que también decide no mostrar la dirección).
- propuesta (Claude eligió, sin aprobar): «Activada: al iniciar sesión te pedimos un código de tu aplicación o uno que te enviamos por correo. Si pierdes el acceso a los dos, no podrás entrar.», sin mostrar la dirección.
- código (desde `wt-correo/src/`): `Bastion.Client/Localization/Strings.es-MX.resx:1098` y `Strings.resx:1099` (`TwoFactorStatusOn`, `TwoFactorScanHint`); `Bastion.Client/Screens/MainMenu/Security/TwoFactorSettingsViewModel.cs:129-137`.
- hecho cuando: el jugador sabe, al activar y en Ajustes, que el correo es la otra llave y qué pasa si pierde las dos
- bloqueada por: nada. El PR Arclyne/bastion#120 ya está en main
