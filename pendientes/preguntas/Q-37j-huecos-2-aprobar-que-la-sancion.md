---
tipo: pregunta
id: Q-37j
fecha: 2026-12-25
autor: jose
estado: abierta
grupo: proyecto
---
# Q-37j · Huecos 2: aprobar que la sanción en plena partida cuente como abandono con elo
Qué hay que decidir: cuando un reporte sanciona a un jugador que está en partida, ¿cuenta como abandono decidido, con elo y un abandono más, aunque lleve menos de 60 s desconectado o esté jugando? Así lo hace el código y lo pide CU-27 RN-13, pero en [[D-278j-solo-la-conexion-perdida-se-libra|D-278j]] esa parte está en «Claude eligió (sin aprobar)»; José solo decidió la regla general de la desconexión.

Qué se sabe (segunda revisión de huecos, caso 07, confirmado por Fable leyendo main 42f324ec): `Bastion.Server.Application/Matches/Abandonment/MatchAbandonmentService.cs:82-98` llama a `Abandon` sin mirar la conexión. CU-27 EX-05 («su rival puede reclamar la victoria a los sesenta segundos») quedó viejo con D-278j: ya no existe el reclamo.

Recomendación de Claude (sin aprobar), añadida al cerrar la segunda revisión: ratificarlo y corregir CU-27 EX-05, que todavía habla de reclamar la victoria. Angel ya lo aprobó en D-151a («en partida cuenta como abandono») y lo pide CU-27 RN-13; a José solo le toca confirmarlo. Si no contara como abandono, el sancionado seguiría jugando la partida en curso. Ojo (revisión de Fable): esto no resuelve T-163j, el rival que reporta gana con elo, y la opción A de Q-29j tampoco, porque los reportes de partida siguen contando. Para T-163j falta decidir otra opción: que la sanción en partida saque al sancionado sin elo para nadie cuando el reporte viene del rival de esa misma partida.

Relacionado: [[T-163j-huecos-que-reportar-al-rival-no|T-163j]] (reportar al rival en plena partida le da la victoria con elo al denunciante) y [[T-181j-huecos-2-no-perder-la-salida|T-181j]].
