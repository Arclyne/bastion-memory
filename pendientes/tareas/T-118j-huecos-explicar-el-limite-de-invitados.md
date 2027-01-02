---
tipo: tarea
id: T-118j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-118j · Huecos: explicar el límite de invitados por red
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: solo entran 5 invitados por red cada hora, lo que deja fuera a casas y escuelas. El servidor calcula los minutos que faltan y el cliente no los usa: «Por ahora no puedes entrar como invitado. Vuelve a intentarlo más tarde.»
- propuesta (Claude eligió, sin aprobar): «Desde esta red ya entraron muchos invitados. Crea una cuenta para jugar ahora, o vuelve a intentarlo más tarde.», con un botón «Crear cuenta».
- código (desde `bastion/src/`): `Bastion.Domain/Accounts/GuestPolicy.cs:10, 13`; `Bastion.Client/Screens/Login/LoginViewModel.cs:482-486, 504-507`.
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#124, fusionado el 2027-01-02: el aviso ofrece crear una cuenta y el límite subió a veinte. Falta: un botón «Crear cuenta» en el aviso; los minutos quedaron fuera a propósito.
- hecho cuando: el rechazo explica qué pasa y ofrece crear una cuenta
- bloqueada por: nada
