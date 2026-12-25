---
tipo: tarea
id: T-156j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-156j · Huecos: recuperar el chat de partida al reconectar
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 8); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: no hay forma de leer el chat guardado de la partida; quien se desconecta y vuelve pierde los mensajes y el otro jugador los ve como enviados.
- código (desde `bastion/src/`): `Bastion.Contracts/Chat/IChatService.cs:34, 53, 77`; `Bastion.Server.Application/Chat/MatchChat/MatchChatService.cs:65-73`.
- hecho cuando: al volver a la partida se ven los mensajes que llegaron mientras no estaba
- bloqueada por: nada
