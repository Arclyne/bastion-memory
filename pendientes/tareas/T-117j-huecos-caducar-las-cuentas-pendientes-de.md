---
tipo: tarea
id: T-117j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-117j · Huecos: caducar las cuentas pendientes de verificar
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: una cuenta pendiente se queda con el apodo y el correo para siempre. Quien escribe mal su correo no puede corregirlo: «Reenviar código» va otra vez al correo equivocado. Cualquiera puede registrar el correo de otra persona y dejárselo ocupado.
- propuesta (Claude eligió, sin aprobar): que la cuenta pendiente caduque y libere sus datos, o dejar corregir el correo antes de verificar.
- código (desde `bastion/src/`): `Bastion.Server.Adapters/Persistence/Repositories/AccountRepository.cs:86-100`; `Bastion.Server.Application/Registrations/AccountRegistrationService.cs:146-178, 196-201`.
- relacionado: T-30j, D-110j.
- ampliación (segunda revisión, caso 23, confirmado por Fable, media): el único freno al reenvío del código es 5 minutos por cuenta y pide solo el identificador, sin contraseña; con una cuenta pendiente que no caduca, el dueño de un correo ajeno puede recibir hasta 288 correos al día (`Bastion.Server.Host/Registrations/RegistrationService.cs:95-104`; `AccountRegistrationService.cs:150-155`). Caducar la cuenta pendiente también corta esto; CU-01 RN-10 se cumple.
- más (segunda revisión, caso 26, confirmado por Fable, media, común): «Más tarde» solo abre un inicio de sesión vacío; ningún texto dice que el código dura 24 horas, que se vuelve iniciando sesión ni que, sin verificar y sin la contraseña, la cuenta se pierde (no hay recuperación de contraseña). Dejar el propio apodo pendiente es tan fácil como cerrar el juego en esa pantalla (`Screens/Registration/EmailVerificationViewModel.cs:181-184`).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#123, fusionado el 2027-01-02: textos y regreso a la verificación. Falta: que la cuenta caduque o se pueda corregir el correo ([[Q-44j-que-hacer-con-un-correo-mal|Q-44j]]).
- hecho cuando: un apodo y un correo no quedan atrapados en una cuenta que nadie verificó
- bloqueada por: nada
