---
tipo: tarea
id: T-211j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-211j · Huecos 2: casos menores de límites en salas
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/15-busqueda-salas-limites.md`, H1, H2, H4, H5 y H6); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- un modo marcado inactivo a mano pasa la cola y falla al crear con «No se pudo crear la partida. Vuelve a buscar.»; ya existe «Ese modo o reloj no está disponible. Elige otro.» y no se usa (`Bastion.Domain/Matchmaking/SearchChoice.cs:19-22`; `Matchmaking/Creation/RankedMatchCreator.cs:47-55`). En salas, el mismo caso da «Algo salió mal. Vuelve a intentarlo.» porque `InvalidOptions` no tiene texto (`Bastion.Client/Screens/MainMenu/Rooms/RoomRejectionText.cs:10-35`); CU-10 FA-04 pide el rango.
- «¿Sigues ahí?» no avisa fuera del juego (ni parpadeo ni sonido); mientras espera respuesta no se empareja, hasta 60 s; el contador de espera pasa a «100:05» (`MatchSearchViewModel.cs:19, 416-421`; `Matchmaking/Pool/MatchmakingPool.cs:115`). Lo demás de esta pantalla es [[T-133j-huecos-aclarar-los-mensajes-de-la|T-133j]] y «avisar cuando falla una operación de un solo sentido» (resuelta en el PR #130).
- entrar bien a una sala no borra los fallos de código; pegar «Sala: K7M2PQ» queda «SALAK7» y cuenta como fallo aunque la pista invita a pegar; «Probaste demasiados códigos…» no dice los segundos que pide CU-11 FA-09 (`Rooms/JoinRoomDialogViewModel.cs:129-140`; `Rooms/RoomRegistry.cs:369-376`). Ver [[T-191j-huecos-2-casos-menores-de-repeticiones|T-191j]].
- volver a retar justo al vencer el reto da «Ya le enviaste un reto. Le quedan 0 s.»; el reto vencido ocupa plaza hasta el barrido (menos de 1 s; `RoomRegistry.cs:236-241`; `Bastion.Domain/Rooms/WaitingRoom.cs:222-225`).
- también en el ranking (segunda revisión, caso 50, confirmado por Fable): un modo marcado inactivo da siempre «No se pudo cargar el ranking.» y «Reintentar» repite la misma petición; hoy solo pasa tocando la base a mano (`Ranking/RankingService.cs:44, 72-78`; `Leaderboard/LeaderboardViewModel.cs:250-253, 362-366`).
- avance (2027-01-01): resuelto en parte en el PR Arclyne/bastion#130, fusionado el 2027-01-02. El código se encuentra dentro del texto pegado ([[D-378j-en-las-salas-enter-contesta-y|D-378j]]) y el modo inactivo tiene su texto en las salas ([[D-379j-la-sala-avisa-lo-que-paso|D-379j]]). Falta lo demás.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
