---
tipo: tarea
id: T-161j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-161j · Huecos: aclarar los mensajes menores de amigos y chat
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 8); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- «Tu mensaje no se envió. Inténtalo de nuevo.» cuando no se sabe; si lo reescribe sale dos veces y CU-20 pide marcarlo «sin confirmar» (ver [[T-114j-huecos-preguntar-como-quedo-una-accion|T-114j]]).
- aceptar una solicitud con la respuesta perdida: el reintento dice «Esta solicitud ya no está disponible.», quita la fila y no recarga la lista.
- el silencio de chat no se levanta en pantalla cuando vence (en la partida nunca); el silenciado en partida no sabe hasta cuándo y el campo no se bloquea.
- aceptar o rechazar desde el aviso emergente puede fallar sin que se vea; si un mensaje falla, el texto escrito se borra y no hay «Reenviar».
- al aceptar, el límite de amigos del otro se explica como si el jugador estuviera enviando.
- escribirle a quien ya te eliminó dice «No se pudo cargar el chat.» con un «Reintentar» que nunca sirve; debería salir «Ya no son amigos. Solo puedes escribir a tus amigos.»
- no hay forma de frenar solicitudes repetidas; bloquear o reportar desde la solicitud quedó fuera del alcance.
- relacionado: «dejar de enviar el chat global a los invitados» (resuelta en el PR #124) (chat global a invitados).
- corrección (segunda revisión, caso 36, confirmado por Fable, baja): con el aviso de silencio en vivo, la partida sí bloquea el campo y muestra la fecha, pero borra lo que el jugador estaba escribiendo (`MatchChatViewModel.cs:132-137`). Lo que dice esta tarea solo pasa si el jugador ya estaba silenciado al entrar a la partida: «No se envió: estás silenciado en el chat.», sin fecha ni bloqueo (`:79-83`). En la partida el silencio vencido nunca se quita.
- más (segunda revisión, caso 41, confirmado por Fable, baja): las solicitudes de amistad no tienen tope por jugador y las caducadas nunca se limpian; solo se filtran al mostrar y se borran si el mismo par vuelve a enviarse una (`FriendRequestService.cs:109-111, 162-174, 199-205, 238-241`; `FriendRequestRepository.cs:45-59`).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
