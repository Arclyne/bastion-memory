---
tipo: tarea
id: T-147j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-147j · Huecos: reintentar la recuperación tras un reinicio
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: la recuperación de partidas al arrancar y el registro de una desconexión se intentan una vez y, si fallan, solo escriben en la bitácora. Si la base no responde al arrancar (en la máquina virtual el servicio puede arrancar antes que SQL Server), se cobra el tiempo que el servidor estuvo apagado y las partidas terminan por reloj con elo; todos siguen «conectados». Si falla el registro de una desconexión, ese jugador queda «conectado» y el rival gana por reloj con elo, no por la regla sin elo.
- propuesta (Claude eligió, sin aprobar): reintentar la recuperación antes de que corran los relojes y reintentar el registro de la desconexión (CU-19 FA-07, RN-05).
- código (desde `bastion/src/`): `Bastion.Server.Host/Matches/MatchConnectionWatcher.cs:36-41, 51-64, 66-79`.
- avance (2027-01-02, visto en el juego): resuelta en el PR Arclyne/bastion#133, abierto y sin fusionar ([[D-401j-el-servidor-insiste-en-anotar-quien|D-401j]]). Borrar esta tarea cuando se fusione.
- hecho cuando: un arranque con la base todavía apagada no hace perder a nadie por tiempo
- bloqueada por: nada
