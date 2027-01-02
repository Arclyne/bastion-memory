---
tipo: tarea
id: T-140j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-140j · Huecos: no cobrar el reloj mientras la base no guarda
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 6); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: si la base falla durante el turno de un jugador sin que el servidor se reinicie, su reloj sigue corriendo y cada jugada dice «No se pudo enviar la jugada. Inténtalo de nuevo.». Al volver la base, el vigilante cierra por tiempo con elo y el jugador lee «Se agotó tu reloj.». El reinicio del servidor sí se compensa; la caída de la base no. En partidas de cuatro empieza una cadena de salidas.
- propuesta (Claude eligió, sin aprobar): no cobrar al turno el tiempo en que no se pudo guardar (reiniciar el inicio del turno como al arrancar); mientras dure, «El servidor no puede guardar jugadas en este momento. Tu reloj sigue corriendo.» o pausar el reloj.
- código (desde `bastion/src/`): `Bastion.Server.Host/Common/ServiceFailureHandler.cs:88`; `Bastion.Server.Host/Matches/MatchClockBackgroundService.cs:41-51`; `Bastion.Server.Adapters/Persistence/Repositories/MatchRepository.cs:348-359`; `Bastion.Domain/Matches/Match.cs:219-235, 386-406`.
- relacionado: D-091a.
- avance (2027-01-01): si la base guardó la jugada y solo falló la respuesta, el servidor ya lo comprueba y avisa a los dos ([[D-390j-si-falla-el-guardado-de-una|D-390j]], PR Arclyne/bastion#131, sin fusionar). Falta lo principal: no cobrar el reloj mientras la base no guarda.
- avance (2027-01-02, visto en el juego): resuelta en el PR Arclyne/bastion#132, abierto y sin fusionar ([[D-398j-el-tiempo-de-una-falla-del|D-398j]]), y Angel la aceptó ([[D-410a-el-reloj-no-se-cobra-durante|D-410a]]). Borrar esta tarea cuando se fusione.
- hecho cuando: una caída de la base no hace perder a nadie por tiempo
- bloqueada por: nada
