---
tipo: tarea
id: T-157j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-157j · Huecos: no marcar como leídos los mensajes que no se ven
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 8); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: la conversación privada sigue «abierta» hasta pulsar «Volver», aunque el panel esté cerrado o en otra pestaña; los mensajes nuevos se marcan como leídos y la insignia no se enciende.
- otra causa (segunda revisión, caso 42, confirmado por Fable, baja-media, poco probable): con la conversación abierta, el primer mensaje que llega después de un corte marca leídos en el servidor todos los de ese autor, también los escritos durante el corte, que no están en pantalla; aparecen al cerrar y reabrir la conversación (`PrivateConversationViewModel.cs:172-178`; `PrivateChatService.cs:140-148`; `MessageRepository.cs:69-76`).
- hecho cuando: un mensaje solo cuenta como leído si la conversación está a la vista
- bloqueada por: nada
