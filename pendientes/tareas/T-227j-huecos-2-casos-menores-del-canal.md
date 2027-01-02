---
tipo: tarea
id: T-227j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-227j · Huecos 2: casos menores del canal de avisos
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/31-transversal-canal-avisos.md`, H1 a H6 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja (poco probable o muy raro)
- chat general: un mensaje que llega mientras se carga el historial se pierde o sale dos veces; el número de mensaje existe pero el cliente no lo usa para juntar las dos fuentes (`Bastion.Client/Screens/MainMenu/Chat/LobbyChat/LobbyChatViewModel.cs:49, 176-210`; `Bastion.Contracts/Notifications/Chat/ChatMessageNotification.cs:9`).
- amigos: la lista que llega tarde pisa una presencia más nueva, y en la primera carga el aviso de presencia se descarta (`Friends/FriendsPanelViewModel.cs:411-422, 442-449`).
- presencia invertida al reconectar rápido: el «desconectado» del canal viejo puede llegar después del «conectado» del nuevo (`Bastion.Server.Host/Sessions/NotificationChannelRegistry.cs:450-459`; `FriendPresenceService.cs:26-55`).
- reto fantasma: `Invite` avisa fuera del candado; si en medio el anfitrión sale o el retado entra a otra sala, el retado ve «{0} te reta a una partida» de un reto que ya no existe, hasta 60 s (`RoomKeeper.cs:128-169, 196-226`; `RoomInvitationViewModel.cs:352-366`).
- suscripción muerta: `RegisterChannel` engancha el cierre sin mirar el estado; si el cliente aborta durante `Subscribe`, los amigos lo ven conectado hasta el primer envío que falle (`NotificationChannelRegistry.cs:105-108`).
- si el canal falla entre `Subscribe` y el primer «sigo aquí», la caída no se nota hasta 60 s (`NotificationClient.cs:212, 263-276, 304-343`).
- prueba en vivo propuesta (sin correr, pide el OK de José): un solo cliente en el menú 35 min sin otros jugadores, para saber si los 30 min de recepción del cliente (`Bastion.Client.Networking/Channels/ChannelLifecycle.cs:15, 30`) tumban el canal; buscar en su bitácora «The notification channel faulted or was closed by the server.» o la insignia «Conexión perdida». Por lectura no pasa: el cliente manda «sigo aquí» cada 60 s.
- relacionado: [[T-213j-huecos-2-casos-menores-de-estado|T-213j]], [[T-158j-huecos-recargar-amigos-y-solicitudes-al|T-158j]].
- más (segunda revisión, caso 39, confirmado por Fable, baja, muy raro): al abrir una conversación privada pasa lo mismo que en el chat general (un mensaje que llega durante la carga desaparece y queda leído, o sale dos veces; `PrivateConversationViewModel.cs:146-155, 172-178, 343-349`); y una carga vieja de amigos o solicitudes borra lo recién avisado (`FriendRequestsViewModel.cs:168-184, 261-273`).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: el canal muerto se revisa al suscribirse y la presencia cuenta los dos equipos. Los demás casos siguen.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo, y la prueba de los 35 min se hizo o se descartó
- bloqueada por: nada
