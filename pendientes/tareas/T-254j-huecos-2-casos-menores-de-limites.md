---
tipo: tarea
id: T-254j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-254j · Huecos 2: casos menores de límites en lo social
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/43-social-limites.md`, H2 a H7 y el hallazgo nuevo de Fable); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- saltos de línea pegados: nada los quita de un mensaje y la fila no tiene tope de líneas; si Gum deja pegarlos, un mensaje de 200 líneas ocupa el chat general de todos (media, poco probable); si no, solo con un cliente modificado. Prueba en el juego propuesta (sin correr, pide el OK de José): pegar 200 líneas de una letra en el chat general y ver la fila en otro cliente (`Bastion.Domain/Chat/ChatPolicy.cs:10-19`; `Bastion.Server.Application/Chat/ChatModerator.cs:21-43`; `Screens/MainMenu/Chat/LobbyChat/ChatMessageRowView.cs:29, 95-100`).
- la conversación privada muestra solo los últimos 50 mensajes, sin aviso ni «cargar más» (`PrivateChatService.cs:93-96`; `Chat/PrivateChat/PrivateConversationViewModel.cs:343-359`).
- el contador del chat sale desde 180, gris en vez de rojo (CU-20 FA-01), y cuenta el texto sin recortar (`Chat/ChatComposerViewModel.cs:12-13, 120-121`; `Chat/ConversationPartFactory.cs:112-115`).
- el buscador dice «Nadie se llama «…»» con menos de 3 letras, con el campo vacío o con un código mal escrito (CU-21 FA-09 pide «ese nombre o código no existe») y corta en 20 resultados sin aviso (`Friends/Search/AddFriendViewModel.cs:78-93, 176-179`; `Friends/Search/PlayerDirectory.cs:12, 35-48`).
- con 100 amigos el buscador sigue ofreciendo «Agregar» y «Llegaste al límite de 100 amigos.» no sugiere revisar la lista (CU-21 FA-02, CU-22 FA-05); el 100 está fijo en el `.resx` aunque existe `FriendshipPolicy.MaximumFriends` (`FriendRelationshipResolver.cs:39-63`; `Friends/FriendRejectionText.cs:17`).
- «Vence mañana» sale aunque queden horas o la solicitud ya haya vencido, y no se actualiza (`Friends/Requests/FriendRequestRowViewModel.cs:11, 27, 40-51`).
- CU-20 FA-06 pide desactivar el envío mientras dura la espera del ritmo; el cliente no lo hace y solo marca la fila con «No se envió: espera unos segundos entre mensajes.» (`LobbyChatViewModel.cs:83`; `ModeratedChatViewModel.cs:94-104`; D-232a dejó ese texto a propósito).
- también (segunda revisión, caso 45, confirmado por Fable, baja): buscar «Invitado#5» responde «Nadie se llama «Invitado#5»»; la base guarda «Guest#N» y la búsqueda solo mira registrados; nada dice que los invitados no tienen amigos (CU-21 PRE-02, RN-07).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
