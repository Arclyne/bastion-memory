---
tipo: tarea
id: T-142j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-142j · Huecos: empezar el turno siguiente cuando se aplica la salida
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, áreas 6 y 7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: en partidas de cuatro, el reloj agotado y la salida por ausencia pasan el turno con la hora teórica (cuando se agotó el reloj o terminaron los 60 s), así que el turno siguiente empieza en el pasado. Normalmente es hasta 1 s (D-091a); después de una caída de la base puede sacar a varios jugadores en cadena.
- propuesta (Claude eligió, sin aprobar): que el turno siguiente empiece cuando se aplica la decisión.
- código (desde `bastion/src/`): `Bastion.Domain/Matches/Match.cs:393-406, 652-657, 686-691, 743-749, 857`; `Bastion.Server.Host/Matches/MatchClockBackgroundService.cs:15`.
- relacionado: D-091a, D-095a, D-289j.
- hecho cuando: ningún jugador pierde reloj por una decisión aplicada tarde
- bloqueada por: nada
