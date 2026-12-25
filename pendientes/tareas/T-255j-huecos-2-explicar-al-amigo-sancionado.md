---
tipo: tarea
id: T-255j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-255j · Huecos 2: explicar al amigo sancionado en el chat y el perfil
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/44-social-sanciones.md`, H2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media con un amigo baneado (baja si está suspendido); común cuando hay un amigo sancionado
- qué pasa: abrir la conversación con un amigo suspendido o baneado busca al otro solo entre cuentas activas y falla antes de leer el historial. Se ven a la vez «No se pudo cargar el chat.» con un «Reintentar» que repite la misma llamada, «Saluda a {0}» y «{0} no está conectado. Leerá tus mensajes cuando entre.» (falso para un baneado); el historial no se puede leer. «Ver perfil» también falla, y retar (muy raro) dice «Ese jugador ya no es tu amigo.». CU-20, CU-23 y CU-08 no dicen nada del amigo sancionado.
- propuesta (Claude eligió, sin aprobar): dejar leer el historial y mostrar un solo texto claro, sin dar el motivo («{0} no está disponible por ahora.»), con el campo bloqueado; lo mismo en el perfil. Definir en los casos de uso qué ve un amigo de un sancionado.
- código (desde `bastion/src/`): `Bastion.Server.Application/PrivateChat/PrivateChatService.cs:91-96, 156-165`; `Bastion.Client/Screens/MainMenu/Chat/PrivateChat/PrivateConversationViewModel.cs:92, 109, 124, 191-195`; `PrivateConversationView.cs:115-119`; `Profiles/ProfileQueryService.cs:94-100`; `Rooms/Invitations/FriendInvitationService.cs:87-93`.
- relacionado: [[T-159j-huecos-dejar-quitar-las-solicitudes-de|T-159j]], [[T-161j-huecos-aclarar-los-mensajes-menores-de|T-161j]], [[T-240j-huecos-2-casos-menores-de-moderacion|T-240j]].
- hecho cuando: el amigo de un sancionado ve un solo texto coherente y puede leer lo que ya se escribieron
- bloqueada por: nada
