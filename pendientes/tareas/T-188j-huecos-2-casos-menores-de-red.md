---
tipo: tarea
id: T-188j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-188j · Huecos 2: casos menores de red en las salas
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/10-salas-red.md`, H2 y la variante de H4); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja, muy raro
- iniciar la partida privada escribe en la base dentro del candado único de todas las salas; con la base lenta, las acciones de sala de otros jugadores pasan de 20 s y fallan (`Bastion.Server.Application/Rooms/RoomRegistry.cs:28-34, 213-224`; `PrivateMatchCreator.cs:43, 50`).
- retar a un amigo que abre una sala y luego se rechaza pasó a [[T-193j-huecos-2-que-retar-a-un|T-193j]] con gravedad media (caso 12).
- avance (2027-01-01): resuelta en el PR Arclyne/bastion#130, abierto y sin fusionar ([[D-383j-empezar-la-partida-no-detiene-a|D-383j]]). Se borra cuando se fusione.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
