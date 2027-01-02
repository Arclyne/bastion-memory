---
tipo: tarea
id: T-208j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-208j · Huecos 2: casos menores de concurrencia en cuenta
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/21-cuenta-concurrencia.md`, H4, H5a y H5b); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- si un equipo verifica el correo mientras otro reenvía, el reenvío da «Espera {0} s para pedir otro código.» con la cuenta ya activa y luego «Esta cuenta no está esperando un código. Intenta iniciar sesión.»; en una variante se envía un código a una cuenta ya activa. Dos verificaciones a la vez, una mala y una buena, pueden rechazar la buena; reintentar funciona (`Bastion.Server.Application/Registrations/AccountRegistrationService.cs:138-142, 160-168, 438-450, 502-515`).
- cambiar la contraseña mientras otro equipo activa el segundo factor deja la llave pendiente guardada; no hace daño (la siguiente activación la sobrescribe); la entrada muerta en la app es [[T-124j-huecos-aclarar-los-mensajes-menores-de|T-124j]] (`Accounts/PasswordChangeService.cs:59-61, 151-176`).
- si un equipo desactiva el segundo factor entre la lectura y el paso de otro que inicia sesión, la pantalla del código da «Algo salió mal. Vuelve a intentarlo.» siempre; cancelar y volver a entrar sirve (`Accounts/Login/LoginService.cs:59-82, 198-204`; `TwoFactorVerifier.cs:87`).
- con el PR #120 (segunda revisión, caso 27, rama del PR #120, confirmado por Fable): en la vía del correo, el tercer punto pasa de «Algo salió mal» a «Se acabó el tiempo. Empieza de nuevo.», que cierra el paso; es más alcanzable porque la app se quita por correo.
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#123, fusionado el 2027-01-02: si la cuenta se verificó durante el reenvío ya no se guarda otro código. Los demás casos siguen.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
