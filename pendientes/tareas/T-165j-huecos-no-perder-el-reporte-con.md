---
tipo: tarea
id: T-165j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-165j · Huecos: no perder el reporte con la conexión caída
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 9); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: si la conexión se cae al enviar, dice «Algo salió mal» y «Vuelve a intentarlo más tarde.» y se pierde lo escrito; el reporte pudo guardarse.
- propuesta (Claude eligió, sin aprobar): «No sabemos si tu reporte llegó. Si ya se guardó, al enviarlo otra vez te diremos que ya lo reportaste.», con un botón «Volver al reporte».
- hecho cuando: lo escrito no se pierde y el jugador sabe cómo comprobarlo
- bloqueada por: [[Q-27j-huecos-reabrir-los-mensajes-genericos-para|Q-27j]]
