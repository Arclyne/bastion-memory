---
tipo: tarea
id: T-210j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-210j · Huecos 2: que dos partidas de cuatro solapadas no descuadren el elo
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/15-busqueda-salas-limites.md`, H3 y el hallazgo nuevo de Fable); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja-media, poco probable
- qué pasa: en cuatro jugadores, quien abandona ya tiene resultado y puede buscar otra partida (D-148a). La estadística se escribe al cerrar cada partida, así que la segunda parte del mismo elo que la primera. Cada pantalla de fin muestra «elo inicial → final» desde ese mismo punto, pero lo guardado es la suma de los dos cambios: ninguna pantalla coincide con lo guardado. El piso de 0 de D-301a es por partida y la suma no tiene piso ni `CHECK`, así que en teoría el elo podría quedar negativo (casi imposible desde 1000).
- propuesta (Claude eligió, sin aprobar): calcular el cambio al cerrar con el elo guardado en ese momento y aplicar el piso a la suma; mostrar en la pantalla de fin el elo real.
- código (desde `bastion/src/`): `Bastion.Server.Adapters/Persistence/Repositories/MatchRepository.cs:198-211`; `Bastion.Server.Application/Matches/Closure/MatchCloser.cs:242-264`; `Matchmaking/Creation/RankedMatchCreator.cs:97-114`; `Bastion.Domain/Statistics/EloPolicy.cs:43`; `ModeStatistic.cs:42-46`; `database/02_create_tables.sql:354-372`.
- hecho cuando: el elo que ve el jugador al terminar es el que queda guardado, y nunca baja de 0
- bloqueada por: nada
