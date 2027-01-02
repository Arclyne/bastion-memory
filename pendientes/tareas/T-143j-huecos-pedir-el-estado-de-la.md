---
tipo: tarea
id: T-143j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-143j · Huecos: pedir el estado de la partida tras 5 segundos sin confirmación
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 6); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: a los 5 s sin confirmación de la jugada, el cliente solo desbloquea y escribe en la bitácora; no pide el estado, como piden CU-13 EX-02 y RN-13, y no avisa al jugador, ni cuando el servidor responde «no es tu turno». Un rechazo sobre un tablero desfasado contradice lo que se ve; CU-13 FA-07 pide reconstruir el tablero.
- propuesta (Claude eligió, sin aprobar): pedir el estado, reconstruir el tablero y avisar al jugador.
- código (desde `bastion/src/`): `Bastion.Client/Screens/Matches/MatchPlayViewModel.cs:608-622, 645-648, 657-662, 693-702`.
- avance (2027-01-01, visto en el juego): resuelta en la rama local `match-state-refresh` de Jose, sin subir ([[D-389j-el-juego-pregunta-al-servidor-cuando|D-389j]]). Borrar esta tarea cuando se fusione.
- hecho cuando: tras una confirmación perdida el tablero vuelve a coincidir con el servidor
- bloqueada por: nada
