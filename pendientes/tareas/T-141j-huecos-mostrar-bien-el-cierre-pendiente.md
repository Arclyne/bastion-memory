---
tipo: tarea
id: T-141j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-141j · Huecos: mostrar bien el cierre pendiente de la partida
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, áreas 6 y 7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: si la base falla al cerrar, el servidor guarda el resultado en memoria, bloquea la partida y reintenta (D-117a); reintentar desde el cliente siempre falla. El ganador lee «No se pudo enviar la jugada. Inténtalo de nuevo.», ve su peón fuera de la meta (la jugada ganadora nunca se dibuja) y segundos después «¡Victoria!». Quien abandona lee «No se pudo cerrar la partida. Inténtalo de nuevo.» y después se le aplica el abandono con elo. Con tablas acordadas lee «No pudimos responder a la oferta de tablas.» y la tarjeta sigue. El rival no recibe nada y no se muestra el identificador de incidencia (CU-18 EX-01).
- propuesta (Claude eligió, sin aprobar): una falla propia del cierre pendiente; «La partida ya terminó, pero todavía no se pudo guardar. Espera aquí: el resultado aparecerá en cuanto se guarde.»; al rival, «La partida está en pausa por un problema nuestro. Espera un momento.»; dibujar la jugada ganadora al anunciar el fin.
- código (desde `bastion/src/`): `Bastion.Server.Application/Matches/Closure/MatchCloser.cs:169-180`; `Bastion.Server.Host/Matches/MatchService.cs:180-186`; `Bastion.Server.Application/Matches/MatchGate.cs:58-68`; `Bastion.Server.Application/Matches/Moves/MatchMoveService.cs:64-68`; `Bastion.Server.Application/Matches/Draws/MatchDrawService.cs:84-88, 123-128`.
- relacionado: D-117a, T-32a.
- hecho cuando: con el cierre pendiente todos saben que la partida terminó y esperan el resultado
- bloqueada por: [[Q-34j-huecos-si-el-abandono-con-el|Q-34j]] (si el abandono se aplica)
