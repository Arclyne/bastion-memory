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
- orden exacto (segunda revisión, caso 39, confirmado por Fable, media, poco probable): `ShowTranscript` no comprueba que la conversación siga siendo la abierta y cada llamada usa su propio canal; si la respuesta de B llega antes que la de A, queda el nombre de B con los mensajes de A y lo escrito va a B. Si A falla tarde, «No se pudo cargar» cae sobre B. «Volver» no cancela la carga (`PrivateConversationViewModel.cs:184-189, 239-244, 343-359`).
- más (segunda revisión, caso 46, confirmado por Fable): la carga vieja apaga la bandera de carga y enciende el campo antes de que llegue la nueva, con los mensajes de A bajo el nombre de B; lo escrito va a B (`PrivateConversationViewModel.cs:182-183, 220-223`).
- hecho cuando: las respuestas tardías no cambian la conversación abierta
- bloqueada por: nada
