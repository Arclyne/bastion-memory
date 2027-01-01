---
tipo: tarea
id: T-126j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-126j · Huecos: decir qué parte del perfil sí se guardó
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: el guardado son dos llamadas. Si solo falla la foto, dice «No pudimos guardar tu perfil. No se aplicó ningún cambio.» aunque el icono y los enlaces sí se guardaron, y el chip y la tarjeta siguen con el icono viejo. Contradice lo que el equipo decidió para CU-07.
- propuesta (Claude eligió, sin aprobar): «Guardamos tu icono y tus enlaces, pero no pudimos guardar la foto. Pulsa Guardar para intentarlo otra vez.»; si rechazó la foto, «Guardamos tu icono y tus enlaces. Esa foto no se puede usar; prueba con otra.»; en los dos casos refrescar el chip y la tarjeta.
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/Settings/ProfileEditViewModel.cs:249-251, 269-277, 419-424`.
- avance (2026-12-31, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#127, sin fusionar; borrar esta tarea cuando se fusione.
- hecho cuando: el aviso coincide con lo guardado y el chip muestra el icono nuevo
- bloqueada por: nada
