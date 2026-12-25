---
tipo: tarea
id: T-219j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-219j · Huecos 2: que el reto a quien está en el fin de partida no se pierda
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/18-busqueda-salas-salidas.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, común (la revancha)
- qué pasa: el servidor da por libre a quien está en la pantalla de fin de partida y le envía el aviso del reto, pero el único que lo escucha es el aviso del menú, que se libera al entrar al versus y solo se recrea al volver al menú. El retado no ve nada; el retador espera 60 s y lee «Tu reto a {0} ya no está disponible.» mientras el amigo aparece conectado. No hay operación para consultar retos pendientes al volver.
- qué pide el caso de uso: CU-23 (aviso emergente al amigo retado).
- propuesta (Claude eligió, sin aprobar): que la pantalla de fin también escuche los retos, o que el servidor no dé por libre a quien no está en el menú y lo diga («Tu amigo está terminando una partida»).
- código (desde `bastion/src/`): `Bastion.Server.Application/Rooms/RoomPlayerVerifier.cs:56-77`; `Bastion.Server.Adapters/Persistence/Repositories/MatchRepository.cs:198-211`; `Bastion.Server.Host/Sessions/NotificationChannelRegistry.cs:355-362`; `Bastion.Client/Screens/MainMenu/Rooms/Invitations/RoomInvitationViewModel.cs:51-52`; `Rooms/PrivateRoomViewModel.cs:626-636`; `Bastion.Client/Screens/Navigator.cs:198-217, 425-446`.
- relacionado: [[T-213j-huecos-2-casos-menores-de-estado|T-213j]] (reto perdido por desconexión).
- hecho cuando: el amigo en la pantalla de fin ve el reto o el retador sabe por qué no llegó
- bloqueada por: nada
