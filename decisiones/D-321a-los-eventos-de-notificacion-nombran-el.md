---
tipo: decision
id: D-321a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: estandar
---
# D-321a · Los eventos de notificación nombran el hecho del juego
- sobre: [[D-315a-los-nombres-del-codigo-no-dicen|D-315a]], T-108a (grupo 3)
- Angel decidió (2026-12-10): aplicar el grupo 3 de T-108a; los eventos que decían «llegó por la red» pasan al hecho del juego en pasado, como `PawnMoved` y `WallPlaced`.
- porqué: `Received` describe el transporte, no lo que pasó; los eventos vecinos (`FriendshipStarted`, `RoomInvitationEnded`, `MatchEnded`) ya usaban el hecho.
- Claude eligió (sin aprobar), con Fable como asesor:
  - `ChatMessageReceived` → `ChatMessagePosted`; `MatchChatMessageReceived` → `MatchChatMessagePosted` (también en `IChatClient`); `PrivateMessageReceived` → `PrivateMessagePosted` («Posted» ya es del servidor: `PostedChatLine`).
  - `FriendRequestReceived` → `FriendshipRequested`, pareja de `FriendshipStarted`; en el servidor `IFriendNotifier.NotifyFriendRequestReceived` → `NotifyFriendshipRequested`.
  - `RoomInvitationReceived` e `IRoomInvitationClient.InvitationReceived` → `RoomInvitationStarted` e `InvitationStarted`, pareja de `…Ended`; `RoomInvitationContractTranslator.ToReceivedEventArgs` → `ToStartedEventArgs`.
  - `MatchPlayViewModel.MatchEndReceived` → `MatchEnded` (usa `MatchEndedEventArgs`).
  - Arrastra EventArgs, `Handle…`/`On…`/`To…`, fakes y pruebas; `ChatContractTranslator.ToReceivedMessage` → `ToOtherPlayerMessage`.
- descartado: `LobbyChatMessagePosted` (bastaba el renombre mínimo que propuso Angel); `InvitedToRoom` (rompe el par con `RoomInvitationEnded`); `…Sent` (también dice dirección).
- se quedan (perspectiva del jugador): solicitudes recibidas y enviadas (`ReceivedRequests`, `IsReceivedTab`, `ShowReceived`), `CountReceived` de sanciones, `MessageSent` y el record `ReceivedInvitation`. Los `Received…` de los fakes de prueba quedan fuera.
- dónde vive: `Bastion.Client.Networking` (`Notifications/`, `Rooms/`, `Chat/`), ViewModels de chat, amigos, invitaciones y partida, y `Bastion.Server.Application/Friends/IFriendNotifier.cs`; rama `game-fact-event-names`, [PR 113](https://github.com/Arclyne/bastion/pull/113), fusionado en main 531d62e el 2026-12-10.
- probado (2026-12-10): compila sin avisos nuevos; pasan Client 1940, Host 875 y Application 824. No se probó en el juego.
