---
tipo: tarea
id: T-181j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-181j · Huecos 2: no perder la salida por sanción cuando falla la base
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/07-partida-sanciones.md`, H1 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, muy raro (solo con una falla de la base en ese momento)
- qué pasa: cuando un reporte sanciona a alguien que está en partida, la sanción y el cierre de sesiones se guardan, pero si después falla la salida de la partida, solo se registra el error y nadie la reintenta. Pasa si falla la lectura, o el guardado en partidas de cuatro (en dos sí hay reintento del cierre). La partida acaba por la regla de ausencia, sin elo, y en dos jugadores el sancionado puede ganar por camino más corto. Además, `ReportService` atrapa las excepciones de EF y de la base, pero el repositorio de salas ya las convierte en `RoomRepositoryException`: si el sancionado era el último de su sala y falla su cierre, la excepción se escapa, se saltan la salida y el aviso de sanción, y el denunciante lee «No se pudo guardar el reporte. Inténtalo otra vez.» aunque todo quedó guardado.
- qué pide el caso de uso: CU-27 RN-13 (la sanción saca de la partida con las consecuencias de un abandono). CU-27 EX-05 («su rival puede reclamar la victoria a los sesenta segundos») quedó viejo con D-278j; avisar a quien lleva los requisitos.
- propuesta (Claude eligió, sin aprobar): reintentar la salida por sanción igual que el cierre pendiente de partida, y atrapar en el reporte las excepciones de repositorio que ya existen.
- código (desde `bastion/src/`): `Bastion.Server.Host/Reports/ReportService.cs:113, 118-129, 154-162`; `Bastion.Server.Application/Matches/Abandonment/MatchAbandonmentService.cs:55, 84, 122`; `Matches/Closure/MatchCloser.cs:169-199`; `Bastion.Server.Adapters/Persistence/DatabaseFailureTranslator.cs:27-33`; `Bastion.Server.Application/Rooms/RoomKeeper.cs:144-146`.
- relacionado: [[T-174j-huecos-2-revisar-reloj-y-ausencia|T-174j]], [[T-163j-huecos-que-reportar-al-rival-no|T-163j]], [[Q-37j-huecos-2-aprobar-que-la-sancion|Q-37j]].
- otra causa (segunda revisión, caso 34, confirmado por Fable, media, muy raro): si falla la confirmación del guardado del reporte, la sanción queda guardada pero el que reporta lee «No se pudo guardar el reporte. Inténtalo otra vez.» y `ReportService.cs:67-79` no saca al sancionado de la partida ni le avisa. CU-27 EX-04 pide decir que pudo haberse enviado.
- hecho cuando: una sanción siempre saca al jugador de su partida y el denunciante no lee un error falso
- bloqueada por: nada
