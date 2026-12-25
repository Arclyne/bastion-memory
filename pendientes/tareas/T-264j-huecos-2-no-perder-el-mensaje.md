---
tipo: tarea
id: T-264j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-264j · Huecos 2: no perder el mensaje privado fallido al cambiar de conversación
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/46-social-salidas.md`, H1 y N1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable
- qué pasa: hay una sola conversación privada compartida. Si el jugador envía un mensaje y antes de la respuesta abre otra conversación o pulsa «Volver», la lista se vacía y el fallo se escribe en una fila que ya no está: «Tu mensaje no se envió. Inténtalo de nuevo.» no se ve y el jugador cree que salió. CU-20 EX-01 y EX-02 piden marcarlo no enviado, conservar el texto y ofrecer reintento. Variante muy rara: un «no son amigos» tardío de A se pinta en la conversación de B («Ya no es tu amigo», «Ya no son amigos. Solo puedes escribir a tus amigos.») y apaga el campo; si después termina la carga de B, el campo se reactiva con el encabezado equivocado.
- propuesta (Claude eligió, sin aprobar): atar cada envío a la conversación que lo hizo; si al volver ya no está abierta, guardar el texto y avisar al reabrirla.
- código (desde `bastion/src/Bastion.Client/Screens/MainMenu/`): `Chat/ChatTabViewModel.cs:61`; `Chat/PrivateChat/PrivateConversationViewModel.cs:153-154, 249-257, 351-356`; `Chat/ModeratedChatViewModel.cs:74, 109`.
- relacionado: [[T-160j-huecos-no-mostrar-una-conversacion-con|T-160j]] (cargas tardías de otra conversación).
- hecho cuando: un mensaje privado que falla siempre se ve como no enviado en su conversación, y nunca se pinta en otra
- bloqueada por: nada
