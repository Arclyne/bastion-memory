---
tipo: decision
id: D-231a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: revision
reglas: E-81
---
# D-231a · Los chats comparten un enfriamiento y se quitan las salas que solo reenviaban
- sobre: D-162a, D-163a, D-165a, D-063j (R-49), D-232a; revisión de clases sobrefragmentadas (grupo A)
- Angel decidió (2026-12-04): se borran `MatchChatRelay`, `IMatchChatRelay`, `PrivateChatRoom` e `IPrivateChatRoom`. `MatchChatService` lee los participantes, guarda el mensaje y avisa él mismo (`IMatchRepository`, `IMatchChatNotifier`); `PrivateChatService` avisa directo con `IPrivateMessageNotifier`. Los tres chats (lobby, partida y privado) usan un solo `IChatCooldown` singleton, y `LobbyChatRoom` pierde `TryStartCooldown`: se queda con el historial, el id de los mensajes y la difusión.
- porqué: el profesor observó que el código está demasiado granular, casi a nivel de método. Lo único propio de esas dos clases era el enfriamiento; lo demás era reenvío a un repositorio y un notificador que ya son singleton. El enfriamiento va con interfaz porque es estado compartido (R-49). Compartirlo hace que un jugador que escribe en un chat espere también en los otros; con la ráfaga de D-232a casi no se nota.
- Claude eligió (sin aprobar): el orden de los parámetros nuevos (moderador, enfriamiento, repositorio, notificador); las pruebas de servicio usan el `ChatCooldown` real, no un fake.
- descartado: un enfriamiento por canal y cuenta (obligaba a darle canal al lobby, que no lo tiene); dejar las clases como estaban.
- dónde vive: rama `chat-token-bucket`, commit f99ac4d, fusionado en main con el PR #78 (2026-12-04) (D-232a va en el siguiente, 12fd471). Ese commit solo compila con 0 avisos y pasan sus 2,317 pruebas; con los dos, 0 avisos y 2,322 pruebas (533 de dominio, 780 de servidor y 1,009 de cliente). No se abrió el juego.
