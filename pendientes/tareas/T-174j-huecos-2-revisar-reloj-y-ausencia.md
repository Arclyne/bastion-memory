---
tipo: tarea
id: T-174j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-174j · Huecos 2: revisar reloj y ausencia antes de aplicar un abandono
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/03-partida-concurrencia.md`, H1, H2 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta, muy raro (ventana de hasta 1 s, mayor si el vigilante del reloj falla)
- qué pasa: la jugada, las tablas y volver a la partida revisan primero si el reloj del turno ya llegó a cero o si vencieron los 60 s de ausencia; abandonar, su vista previa y la salida por sanción no. En esa ventana, en dos jugadores, quien abandona pierde elo y suma un abandono, y gana un rival que ya había perdido por tiempo («{0} abandonó la partida.» en vez de «Se agotó el reloj de {0}.»); con un rival ausente, la partida que tocaba cerrar sin elo queda con elo. En cuatro, quien abandona queda 4.º y el que se quedó sin tiempo 3.º, y ese duelo de elo se invierte. La sanción además usa la hora tomada antes de guardar el reporte.
- qué piden los casos de uso: CU-18 FA-04 y RN-09 (victoria por reloj), CU-17 («última posición entre los activos»).
- propuesta (Claude eligió, sin aprobar): que abandonar, su vista previa y la sanción resuelvan antes el reloj agotado y la ausencia vencida, igual que la jugada.
- código (desde `bastion/src/`): `Bastion.Server.Application/Matches/Abandonment/MatchAbandonmentService.cs:38-50, 72-98`; `Matches/Moves/MatchMoveService.cs:111-128`; `Bastion.Domain/Matches/Match.cs:149-163, 393-406, 728-786`; `Bastion.Server.Host/Reports/ReportService.cs:67, 76`.
- relacionado: [[T-163j-huecos-que-reportar-al-rival-no|T-163j]] (reportar al rival en plena partida), [[T-142j-huecos-empezar-el-turno-siguiente-cuando|T-142j]].
- corrección (segunda revisión, caso 06, confirmada por Fable): la jugada, las tablas y volver solo revisan el reloj, no la ausencia; `HasAbsenceToResolve` solo lo llama el vigilante (`Clock/MatchClockService.cs:102`). Una jugada del rival con la ausencia ya vencida se acepta, y si llega a la meta gana con elo. El arreglo debe revisar las dos cosas en todas las acciones, no copiar el de la jugada.
- hecho cuando: un abandono o una sanción nunca le gana la precedencia a un reloj agotado o a una ausencia vencida
- bloqueada por: nada
