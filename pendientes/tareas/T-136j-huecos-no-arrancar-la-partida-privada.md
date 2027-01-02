---
tipo: tarea
id: T-136j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-136j · Huecos: no arrancar la partida privada para quien salió
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: el inicio de la partida privada no revisa quién sigue conectado. Si el jugador ya estaba «listo», le llega la partida y le corre el reloj aunque su pantalla le dijo «Saliste de la sala porque se perdió la conexión.»
- propuesta (Claude eligió, sin aprobar): revisar la conexión de todos antes de iniciar.
- avance (2027-01-01): resuelta en el PR Arclyne/bastion#130, abierto y sin fusionar ([[D-383j-empezar-la-partida-no-detiene-a|D-383j]]). Se borra cuando se fusione.
- hecho cuando: la partida privada solo arranca con jugadores conectados
- bloqueada por: nada
