---
tipo: tarea
id: T-160j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-160j · Huecos: no mostrar una conversación con el nombre de otro amigo
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 8); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: con la red lenta, una conversación privada puede mostrarse con el nombre de otro amigo, y lo que escriba va a la persona equivocada. Depende del orden en que lleguen las respuestas; no se reprodujo.
- propuesta (Claude eligió, sin aprobar): descartar las respuestas de una conversación que ya no es la abierta.
- hecho cuando: las respuestas tardías no cambian la conversación abierta
- bloqueada por: nada
