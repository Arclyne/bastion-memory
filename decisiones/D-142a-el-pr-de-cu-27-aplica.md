---
tipo: decision
id: D-142a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: alcance
---
# D-142a · El PR de CU-27 aplica el strike sin avisos en vivo
- Angel decidió (2026-11-30, tarjeta «Qué parte de los strikes automáticos entra en este PR», opción «Núcleo ahora, avisos en vivo después»): el PR de CU-27 crea la sanción del strike, cambia el estado de la cuenta, cierra sus sesiones, escribe `ModerationLog` y saca al jugador de su sala. Sacarlo de la partida en curso y los avisos `ACCOUNT_SANCTIONED` y `CHAT_RESTRICTED` quedan para después (los construyó D-151a).
- porqué: el núcleo cumple REQ D-26 y se prueba con pruebas unitarias; los avisos en vivo tocan el canal de notificaciones y la partida, y agrandaban el PR.
- Claude eligió (sin aprobar): tres jugadores distintos con reportes `PENDING` dan el strike (`ReportPolicy.StrikeReporterCount`); el número del strike es sanciones recibidas + 1 (`StrikePolicy`): 1, chat 24 h; 2, cuenta suspendida 7 días; 3 o más, baneo permanente; una cuenta `Banned` no recibe más strikes. La fila `Account` del reportado se bloquea con `UPDLOCK, ROWLOCK` dentro de la transacción para que dos reportes a la vez no den dos strikes. El servidor deduce la sala del reportante en memoria en lugar de creerle al cliente. Fable 5.2 revisó.
- descartado: moderadores humanos (CU-27 ya no los tiene).
- dónde vive: `PlayerReportService`, `StrikePolicy`, `ReportPolicy`, `Sanction.ForStrike`, `Account.ApplySanction`; PR Arclyne/bastion#53, rama `report-player`, commit `8e03816` sobre main a29e21b (2026-11-30), sin fusionar.
