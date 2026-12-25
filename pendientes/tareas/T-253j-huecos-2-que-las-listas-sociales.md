---
tipo: tarea
id: T-253j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-253j · Huecos 2: que las listas sociales no pasen el tamaño del enlace
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/43-social-limites.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, muy raro
- qué pasa: solo Perfiles usa el enlace de 512 KB; amigos y conversaciones van con el de 64 KB por defecto. La lista de conversaciones privadas (que incluye ex amigos) y la de solicitudes de amistad no tienen tope. Estimación de Fable, sin medir: unas 230 conversaciones con últimos mensajes largos (unas 100 si llevan acentos), o unas 850 a 1,400 solicitudes vigentes, bastan para pasar el tamaño; desde ahí el jugador lee «No se pudo cargar el chat.» o «No se pudieron cargar tus solicitudes.» con un «Reintentar» que nunca sirve. Las demás respuestas sociales tienen tope (amigos 100, búsqueda 20, conversación 50, chat general 50).
- propuesta (Claude eligió, sin aprobar): paginar o acotar las dos listas (por ejemplo, las 50 conversaciones más recientes y las solicitudes vigentes con tope), y ponerle tope a las solicitudes pendientes por jugador ([[T-161j-huecos-aclarar-los-mensajes-menores-de|T-161j]]).
- código (desde `bastion/src/`): `Bastion.Client.Networking/ServerConnection.cs:64-65`; `Channels/ChannelLifecycle.cs:23-34`; `Bastion.Server.Host/ServiceBindings.cs:19-22, 38-47`; `Bastion.Server.Application/PrivateChat/PrivateChatService.cs:44-82`; `MessageRepository.cs:45-57`; `Friends/Requests/FriendRequestService.cs:57-113`; `FriendRequestRepository.cs:45-59`.
- hecho cuando: ninguna respuesta social puede pasar el tamaño de su enlace
- bloqueada por: nada
