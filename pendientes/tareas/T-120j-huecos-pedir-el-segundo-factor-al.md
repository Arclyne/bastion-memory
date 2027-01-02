---
tipo: tarea
id: T-120j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-120j · Huecos: pedir el segundo factor al cambiar la contraseña
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: con la sesión abierta y la contraseña, alguien cambia la contraseña sin código del segundo factor y sin aviso por correo; activar el segundo factor tampoco avisa. Sin recuperación de contraseña (D-140a), el dueño pierde la cuenta. Cumple CU-04 pero contradice el criterio de CU-06.
- propuesta (Claude eligió, sin aprobar): pedir el código del segundo factor si está activo, y avisar por correo al cambiar la contraseña y al activar el segundo factor.
- código (desde `bastion/src/`): `Bastion.Server.Application/Accounts/Passwords/PasswordChangeService.cs:43-64`; `Bastion.Server.Application/Accounts/TwoFactor/TwoFactorSettingsService.cs:68-77, 111-120`.
- relacionado: T-36a (aviso por correo al cambiar la contraseña), T-100j.
- avance (2026-12-31, cotejado leyendo el código): resuelto en parte en los PR Arclyne/bastion#125 y #126, fusionados el 2027-01-02: llega un correo al cambiar la contraseña y al activar el segundo factor. Angel decidió que también se pida el código ([[D-408a-cambiar-la-contrasena-pide-el-codigo|D-408a]]); falta construirlo y nadie lo tiene asignado.
- hecho cuando: quien tiene la sesión y la contraseña no puede quitarle la cuenta a un dueño con segundo factor sin que se entere
- bloqueada por: nada
