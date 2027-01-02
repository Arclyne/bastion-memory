---
tipo: tarea
id: T-137j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-137j · Huecos: avisar y vetar bien al expulsado
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: el jugador que quedó sentado sin saberlo es expulsado y vetado sin aviso, porque el aviso se descarta cuando no tiene sala en pantalla; con el código lee «No puedes entrar a esa sala. Revisa el código o pide uno nuevo.» Además, expulsar a quien acaba de salir no le impide volver, aunque el diálogo lo prometía y CU-12 lo pide.
- propuesta (Claude eligió, sin aprobar): mostrar «{anfitrión} te sacó de su sala. No puedes volver a entrar a esa sala.» aunque no tenga sala en pantalla, y agregar a la lista de expulsados también a quien ya salió.
- avance (2027-01-01): resuelta en el PR Arclyne/bastion#130, abierto y sin fusionar ([[D-379j-la-sala-avisa-lo-que-paso|D-379j]] y [[D-382j-el-expulsado-que-ya-habia-salido|D-382j]]). Se borra cuando se fusione.
- hecho cuando: el expulsado se entera y no puede volver, salga antes o después
- bloqueada por: nada
