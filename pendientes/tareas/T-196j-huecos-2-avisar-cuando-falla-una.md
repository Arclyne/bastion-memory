---
tipo: tarea
id: T-196j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-196j · Huecos 2: avisar cuando falla una operación de un solo sentido
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/13-busqueda-salas-caidas.md`, H6b, H7 y N1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable (base caída)
- qué pasa: «Sigo aquí», «Cancelar» la búsqueda y «Salir» de la sala son de un solo sentido: el cliente no espera respuesta y da la acción por hecha. Si la base falla al verificar la sesión, el servidor no la aplica y nadie se entera. Tras «Sigo aquí» sale después «Se canceló la búsqueda porque no respondiste a tiempo.», que es falso; tras «Cancelar» el jugador sigue en la cola y puede caerle una clasificatoria con elo; tras «Salir» sigue sentado y lee «Ya estás en una sala.» o «Sal de tu sala privada antes de buscar partida.», y puede ser arrastrado a una partida privada.
- propuesta (Claude eligió, sin aprobar): que esas tres operaciones respondan (o que el servidor avise el fallo por el canal de avisos) y que el cliente solo cambie la pantalla al confirmar.
- código (desde `bastion/src/`): `Bastion.Contracts/Matchmaking/IMatchmakingService.cs:38-39, 45-46`; `Bastion.Contracts/Rooms/IRoomService.cs:129-130`; `Bastion.Server.Host/Matchmaking/MatchmakingService.cs:93-102`; `Bastion.Server.Host/Rooms/RoomService.cs:119-137`; `Bastion.Client/Screens/MainMenu/MatchSearchViewModel.cs:216-217, 232-237`; `Rooms/PrivateRoomViewModel.cs:532`.
- relacionado: [[T-130j-huecos-cancelar-la-busqueda-solo-cuando|T-130j]] (la misma propuesta para cancelar), [[T-133j-huecos-aclarar-los-mensajes-de-la|T-133j]], [[T-134j-huecos-preguntar-por-la-sala-tras|T-134j]], [[T-187j-huecos-2-resincronizar-la-sala-del|T-187j]].
- avance (2027-01-01): resuelta en el PR Arclyne/bastion#130, abierto y sin fusionar ([[D-380j-salir-de-la-sala-espera-la|D-380j]]). Se borra cuando se fusione. «Sigo aquí» y «Cancelar» ya estaban en el #129.
- hecho cuando: ninguna de las tres operaciones cambia la pantalla sin saber que el servidor la aplicó
- bloqueada por: nada
