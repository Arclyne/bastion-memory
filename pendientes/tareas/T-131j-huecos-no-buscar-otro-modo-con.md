---
tipo: tarea
id: T-131j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-131j · Huecos: no buscar otro modo con una búsqueda viva
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 4); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: si quedó una búsqueda viva sin que el jugador lo supiera, buscar con otro modo pinta el modo nuevo pero el servidor conserva el viejo; termina en una clasificatoria con un modo o un reloj que no eligió.
- propuesta (Claude eligió, sin aprobar): reemplazar la búsqueda, o responder «Ya estabas en la cola de {modo}. Cancela para cambiar de modo.»
- código (desde `bastion/src/`): `Bastion.Server.Application/Matchmaking/Search/MatchSearchService.cs:53`.
- avance (2027-01-01, visto en el juego): resuelta en la rama local `match-search-latest-choice` de Jose, sin subir ([[D-373j-la-ultima-busqueda-reemplaza-a-la|D-373j]]). Borrar esta tarea cuando se fusione.
- hecho cuando: el modo que ve el jugador es el que usa el servidor
- bloqueada por: nada
