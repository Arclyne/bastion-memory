---
tipo: tarea
id: T-237j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-237j · Huecos 2: quitar al amigo eliminado de la lista del otro
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/39-social-red.md`, H9); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media-baja, común (cada vez que alguien elimina a un amigo)
- qué pasa: no hay aviso de eliminación y la presencia solo va a amigos vigentes, así que el eliminado conserva la fila con la presencia congelada. Si lo reta (el botón solo se habilita si quedó como conectado) lee «Ese jugador ya no es tu amigo.» y la fila se queda.
- qué pide el caso de uso: CU-24 POST-02 (desaparece de las dos listas); RN-03 pide no avisar, así que recargar en silencio cumple las dos.
- propuesta (Claude eligió, sin aprobar): un aviso silencioso que solo quite la fila, o recargar amigos al recibir «ya no es tu amigo».
- código (desde `bastion/src/`): `Bastion.Server.Application/Friends/IFriendNotifier.cs:10-14`; `Friends/Presence/FriendPresenceService.cs:57-66`; `Rooms/Invitations/FriendInvitationService.cs:96-100`; `Bastion.Client/Screens/MainMenu/Friends/FriendActionsMenu.cs:52-54`; `FriendActionsViewModel.cs:133-144`.
- más (segunda revisión, caso 42, confirmado por Fable, baja): la conversación con un ex amigo sigue en la lista y no se puede borrar ni ocultar (ningún caso de uso lo pide; `PrivateChatService.cs:49-77`). Además, eliminar a un amigo que ya te eliminó responde `NotFriends` y el cliente podría tratarlo como rechazo, contra CU-24 FA-03 (`FriendListService.cs:53-60`; `FriendActionsViewModel.cs:176-180, 221-230`); falta ver qué texto sale.
- hecho cuando: el eliminado deja de ver al otro en su lista sin recibir un aviso
- bloqueada por: nada
