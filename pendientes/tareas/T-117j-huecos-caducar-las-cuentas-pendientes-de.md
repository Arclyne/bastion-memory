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
- hecho cuando: un apodo y un correo no quedan atrapados en una cuenta que nadie verificó
- bloqueada por: nada
