---
tipo: tarea
id: T-230j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-230j · Huecos 2: casos menores de base caída
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/34-transversal-base-caida.md`, H3, H4 y H6); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- si «Cerrar sesión» falla por la base, el cliente sale igual, pero los amigos lo ven conectado hasta recargar y la sesión queda abierta en la base (`Bastion.Client/Screens/MainMenu/Settings/SettingsViewModel.cs:196-218`; `Bastion.Server.Application/Friends/Presence/FriendPresenceService.cs:42-54`; `LogoutService.cs:44-48`).
- historial: con la página ya cargada y la base lenta sale «Se perdió la conexión.» sin botón para reintentar (`History/MatchHistoryViewModel.cs:337-347`).
- solicitudes de amistad: no hay «Reintentar», y en la primera carga fallida salen juntos «No tienes solicitudes nuevas» y «No se pudieron cargar tus solicitudes.» (`Friends/Requests/FriendRequestsViewModel.cs:45-49, 253, 278`).
- amigos: «Aún no tienes amigos» junto al texto de falla, si la lista ya estaba vacía y falla una recarga (`Friends/FriendsPanelViewModel.cs:274, 356`).
- abrir una conversación privada marca leídos antes de leer el silencio; si falla la segunda lectura se apaga la insignia de no leídos (`Bastion.Server.Application/PrivateChat/PrivateChatService.cs:102, 107`).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
