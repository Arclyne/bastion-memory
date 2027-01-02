---
tipo: tarea
id: T-195j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-195j · Huecos 2: confirmar si la partida existe antes de avisar que no se creó
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/13-busqueda-salas-caidas.md`, H2, H3 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta, muy raro (clasificatoria); media en la privada
- qué pasa: si la base guarda la partida pero falla después (sin reintentos de EF), el servidor avisa que no se pudo crear. En la clasificatoria, los jugadores ya salieron de la cola, leen «No se pudo crear la partida. Vuelve a buscar.» y al buscar «Ya tienes una partida en curso.»; la partida queda con todos «conectados» y el reloj decide con elo una partida que nadie ve. En la privada, reintentar «Iniciar» da siempre «Algo salió mal. Vuelve a intentarlo.» (`InvalidOperationException` no traducida) y la partida corre por reloj sin elo.
- qué piden los casos de uso: CU-09 EX-02 (estado indeterminado: comprobar antes de decidir) y CU-10 EX-02 (consultar el estado real de la sala).
- propuesta (Claude eligió, sin aprobar): ante un fallo al guardar, consultar si la partida quedó escrita; si existe, avisar la partida encontrada en lugar del fallo.
- código (desde `bastion/src/`): `Bastion.Server.Application/Matchmaking/RankedMatchCreator.cs:72-76, 92`; `MatchmakingPool.cs:124-127`; `Rooms/RoomRegistry.cs:209-226`; `Rooms/PrivateMatchCreator.cs:43-50`; `Bastion.Domain/Rooms/Room.cs:69-76, 102-108`; `Bastion.Server.Adapters/AdaptersRegistration.cs:45, 103-106`.
- relacionado: [[T-113j-huecos-reintentar-la-vuelta-a-la|T-113j]] (sin botón para volver a la partida).
- avance (2027-01-01, comprobado con una base real): la clasificatoria está resuelta en el PR Arclyne/bastion#129, abierto y sin fusionar ([[D-375j-si-la-partida-no-se-guarda|D-375j]]). Falta la partida privada.
- avance (2027-01-01): resuelta en el PR Arclyne/bastion#130, abierto y sin fusionar ([[D-383j-empezar-la-partida-no-detiene-a|D-383j]]). Se borra cuando se fusione. La clasificatoria ya estaba en el #129.
- hecho cuando: una partida que quedó guardada nunca se anuncia como fallida
- bloqueada por: nada
