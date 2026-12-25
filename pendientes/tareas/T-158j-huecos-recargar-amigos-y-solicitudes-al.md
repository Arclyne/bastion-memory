---
tipo: tarea
id: T-158j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-158j · Huecos: recargar amigos y solicitudes al reconectar
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 8); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: al reconectar en el menú no se recargan los amigos ni las solicitudes; la presencia se queda congelada y las solicitudes nuevas no aparecen.
- también el chat general (segunda revisión, caso 31, confirmado por Fable, baja): al reconectar en el menú solo se recargan ranking e historial; el chat general no se vuelve a leer y los mensajes del corte faltan sin señal (`MainMenuViewModel.cs:200-209`). No se revisó si las conversaciones privadas tienen el mismo hueco.
- tras un reinicio del servidor (segunda revisión, caso 32, confirmado por Fable, baja): el chat general vive solo en memoria y su número de mensaje vuelve a 0; quien estaba conserva mensajes viejos y quien entra después ve vacío; «{0} conectados» solo se escribe al cargar y queda viejo siempre (`LobbyChatRoom.cs:11-13`; `LobbyChatViewModel.cs:213`).
- confirmado para el chat privado (segunda revisión, caso 39, confirmado por Fable, baja): al reconectar en el menú ni la lista de conversaciones privadas ni la abierta se vuelven a leer; los mensajes del corte faltan y la insignia cuenta de menos (`MainMenuViewModel.cs:200-209`).
- más (segunda revisión, caso 33, confirmado por Fable, baja): «Retar a jugar» depende de la presencia guardada y queda apagado si quedó vieja (salida: la tarjeta del jugador); la conversación privada abierta solo se lee al abrirla. La pestaña Chat sí recarga el chat general y la insignia.
- hecho cuando: después de reconectar la lista coincide con el servidor
- bloqueada por: nada
