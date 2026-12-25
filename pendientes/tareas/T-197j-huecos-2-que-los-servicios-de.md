---
tipo: tarea
id: T-197j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-197j · Huecos 2: que los servicios de fondo no detengan el servidor
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/13-busqueda-salas-caidas.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, muy raro (no comprobado ejecutando)
- qué pasa: los servicios de fondo que revisan la cola y vencen los retos no atrapan excepciones en su ciclo, y no hay `HostOptions`; con el valor por defecto de .NET, una excepción no traducida (por ejemplo `InvalidOperationException` o `ArgumentException` al crear la partida) detendría todo el servidor. La base caída no lo dispara porque se traduce. El reloj de partida y el reintento de cierres solo atrapan su excepción de repositorio.
- propuesta (Claude eligió, sin aprobar): atrapar y registrar cualquier excepción dentro de cada vuelta del ciclo, y fijar el comportamiento ante excepciones del host.
- código (desde `bastion/src/`): `Bastion.Server.Host/Matchmaking/MatchmakingBackgroundService.cs:28-35`; `Rooms/RoomInvitationExpiryService.cs:28-36`; `Matches/MatchClockBackgroundService.cs:41-51`; `MatchClosureRetryBackgroundService.cs:38-44`; `Program.cs:72-74`.
- hecho cuando: una excepción en un servicio de fondo se registra y el servicio sigue
- bloqueada por: nada
