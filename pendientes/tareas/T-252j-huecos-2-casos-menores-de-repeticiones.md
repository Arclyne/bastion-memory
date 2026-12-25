---
tipo: tarea
id: T-252j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-252j · Huecos 2: casos menores de repeticiones en lo social
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/40-social-repeticiones.md`, H1, H3, H6 y H8); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- cualquier clic en «Enviar» con el campo vacío, también el segundo de un doble clic, muestra «No se envió: escribe entre 1 y 200 caracteres.» debajo de un mensaje que sí salió; CU-20 FA-01 pide no enviar nada sin aviso (`Screens/MainMenu/Chat/ChatComposerViewModel.cs:105-112`; `Chat/LobbyChat/LobbyChatViewModel.cs:166`; `Chat/PrivateChat/PrivateConversationViewModel.cs:243`; `Screens/Matches/MatchChatViewModel.cs:71`).
- con un resultado viejo, «Ya es tu amigo» no marca la fila como amigo ni apaga el botón del buscador (CU-21 FA-07); en la tarjeta pasa igual con «Ya le enviaste una solicitud.» (`Friends/Search/AddFriendViewModel.cs:202-210`; `Profile/PlayerCardActionsViewModel.cs:193-197`).
- «Cancelar» y Escape cierran la confirmación de eliminar amigo mientras se envía y el amigo se elimina igual; si falla con el diálogo cerrado, el error no se ve. El reporte sí lo impide (`Friends/Roster/RemoveFriendDialogView.cs:63-64, 80-83`; `FriendActionsViewModel.cs:155-159, 173-174`; `MainMenuView.cs:161-165`).
- documento: CU-27 FA-09 aún pide el tiempo de espera al pasar el tope de reportes; D-296j lo quitó, así que el caso de uso está desactualizado.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
