---
tipo: tarea
id: T-240j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-240j · Huecos 2: casos menores de moderación
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/36-transversal-moderacion.md`, H3, H4 y N1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- una cuenta con la suspensión vencida sigue oculta en búsqueda, código de amigo, ranking, perfil, chat privado e invitaciones hasta que vuelve a entrar; sus amigos reciben «jugador no encontrado». CU-01 RN-16 dice que la vigencia la decide la sanción (`Bastion.Server.Adapters/Persistence/ActivePlayerQuery.cs:13-15`; `Profiles/ProfileQueryService.cs:94-102`; `PrivateChatService.cs:156-165`; `Rooms/Invitations/FriendInvitationService.cs:89`).
- el tope de 5 reportes al día se cuenta bajo el bloqueo del reportado, así que dos envíos simultáneos de la misma cuenta contra reportados distintos pueden pasarlo; no hay doble sanción (`Moderation/PlayerReportService.cs:155-157`; `ReportRepository.cs:50-57`).
- el silencio de chat en vivo no avisa fuera del chat y no da el motivo, aunque CU-20 FA-03 paso 1 lo pide (`Bastion.Client/Screens/MainMenu/Chat/ChatTabViewModel.cs:203-217`).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
