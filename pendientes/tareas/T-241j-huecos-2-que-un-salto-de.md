---
tipo: tarea
id: T-241j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-241j · Huecos 2: que un salto de la hora del servidor no cierre partidas
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/35-transversal-reloj.md`, H1 y N1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta, muy raro en una VM (poco probable si el servidor corre en una laptop que se suspende)
- qué pasa: el servidor mide todo con la hora de pared (`TimeProvider.System`), sin reloj monotónico. Si el servidor se suspende o su hora salta adelante más que el reloj restante del jugador en turno, el siguiente tic cierra la partida por tiempo, con elo; un salto menor le cobra esos segundos, y las ausencias abiertas consumen sus 60 s de golpe. La recuperación solo corre al arrancar, así que no se perdona nada (CU-19 RN-05 y FA-07). Con un salto atrás: el turno en curso sale gratis; el ritmo del chat rechaza todo durante el salto con «No se envió: espera unos segundos entre mensajes.»; abrir una conversación con mensajes sin leer de antes del salto viola `CK_Message_ReadAt`. Esperas, bloqueos y sanciones se alargan o acortan (inferido).
- propuesta (Claude eligió, sin aprobar): medir duraciones (turnos, ausencias, ritmo del chat) con un reloj monotónico y detectar un salto grande de la hora de pared como si fuera un reinicio, pasando por la misma recuperación; acotar `ReadAt` a no ser menor que `SentAt`.
- código (desde `bastion/src/`): `Bastion.Server.Host/ServiceRegistration.cs:132`; `Matches/MatchClockBackgroundService.cs:53-60`; `Bastion.Domain/Matches/Match.cs:369-407, 933-938`; `Bastion.Server.Adapters/Persistence/Repositories/MatchRepository.cs:348-376`; `Matches/MatchConnectionWatcher.cs:36-41`; `Bastion.Server.Application/Chat/ChatRateLimiter.cs:16-37`; `MessageRepository.cs:69-75`; `bastion/database/07_create_private_messages.sql:80`.
- relacionado: «reintentar la recuperación tras un reinicio» (resuelta en el PR #133), [[Q-36j-huecos-2-que-tiempo-se-perdona|Q-36j]] (qué se perdona tras un reinicio), [[T-217j-huecos-2-sugerir-revisar-la-hora|T-217j]] (mismo origen: los códigos de la app dejan de coincidir).
- hecho cuando: un salto de la hora del servidor no cierra partidas ni bloquea el chat
- bloqueada por: nada
