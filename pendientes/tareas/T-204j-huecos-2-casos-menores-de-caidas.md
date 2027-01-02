---
tipo: tarea
id: T-204j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-204j · Huecos 2: casos menores de caídas en cuenta
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/22-cuenta-caidas.md`, H4 y el hallazgo nuevo de Fable); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja, muy raro
- el SMTP tiene un plazo único de 10 s y no reintenta, aunque CU-02 EX-06 paso 1 habla de reintentos; que un correo aceptado se marque «no enviado» por el cierre no se pudo comprobar (`Bastion.Server.Adapters/Mail/SmtpVerificationEmailSender.cs:15, 105-119`).
- si al reenviar fallan el correo y luego la reversión, quedan 5 minutos de espera por un correo que no salió y el código anterior ya invalidado (`Bastion.Server.Application/Registrations/AccountRegistrationService.cs:159-175`).
- la entrada de invitado trabaja con la base dentro de un candado estático; con la base caída las entradas se encolan y el cliente corta a los 20 s con «se perdió la conexión» (`Accounts/Guests/GuestEntryService.cs:19, 44`; `Bastion.Client.Networking/Channels/ChannelLifecycle.cs:14`); ver [[T-202j-huecos-2-casos-menores-de-red|T-202j]].
- también en el PR #120 (segunda revisión, caso 28, rama del PR #120, confirmado por Fable, baja, muy raro): si el correo del segundo factor no sale y la base falla al deshacer, queda vigente un código que nadie recibió, con el minuto de espera y «Algo salió mal» (`wt-correo/src/.../TwoFactorVerifier.cs:270-281`).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#123, fusionado el 2027-01-02: la conexión con el correo se reintenta una vez. Falta: la entrada de invitado consulta la base dentro de un candado, y lo mismo en el segundo factor si la base falla al deshacer.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
