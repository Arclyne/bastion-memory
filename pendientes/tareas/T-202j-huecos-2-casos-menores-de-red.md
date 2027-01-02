---
tipo: tarea
id: T-202j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-202j · Huecos 2: casos menores de red en cuenta
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/19-cuenta-red.md`, H2, H4 y H5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- cada respuesta perdida al entrar como invitado gasta uno de los 5 lugares por red y hora; quedar fuera exige 5 pérdidas en una hora (`Bastion.Server.Application/Accounts/Guests/GuestEntryService.cs:110-119`; `AccessLogRepository.cs:31-35`). El invitado sin uso está aceptado por D-132j; el texto del límite es [[T-118j-huecos-explicar-el-limite-de-invitados|T-118j]].
- tras una respuesta perdida al verificar el correo, volver a pulsar «Verificar» da «El código no es válido. Revísalo o pide otro.» con la cuenta ya activa; CU-02 EX-03 pide decir que la cuenta pudo activarse (`AccountRegistrationService.cs:447-450`; `Bastion.Client/Screens/Registration/EmailVerificationViewModel.cs:263-269`).
- una respuesta perdida al iniciar sesión muestra «Se perdió la conexión / Vuelve a intentarlo más tarde.» sin «Reintentar», aunque repetir no hace daño; CU-01 EX-03 vuelve al paso 2 (`Bastion.Client/Screens/Login/LoginViewModel.cs:439-445`). La sesión huérfana de 24 h no tiene efecto visible.
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#123, fusionado el 2027-01-02: tras perder la respuesta al verificar el correo se vuelve al inicio con el correo escrito. Falta: decir que la cuenta pudo activarse.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
