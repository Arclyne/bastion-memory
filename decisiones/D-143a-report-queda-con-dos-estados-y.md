---
tipo: decision
id: D-143a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: datos
---
# D-143a · Report queda con dos estados y Sanction sin moderador
- Claude eligió (sin aprobar): el script `database/15_report_players.sql` deja `Report` con dos estados (`PENDING`, `ATTENDED`), quita las columnas del moderador y agrega `RoomId` (la sala de la prueba, CU-27 RN-09) y `SanctionId` (el strike que lo atendió, RN-10); un reporte lleva partida o sala, nunca las dos. `Sanction` pierde `ModeratorId` y `ReportId` (un strike junta varios reportes) y `SanctionType` pasa a columna calculada desde `EndedAt`. `ModerationLog.ModeratorId` acepta nulo cuando actúa el servidor.
- porqué: las tablas venían de la versión con moderadores; los reportes existentes se conservan (resueltos pasan a `ATTENDED` con su última sanción; en revisión vuelven a `PENDING`). El script es re-ejecutable.
- descartado: tablas nuevas para strikes.
- dónde vive: `database/15_report_players.sql`, `ReportConfiguration`, `ModerationLogEntryConfiguration`, `SanctionConfiguration`; PR Arclyne/bastion#53, rama `report-player`, commit `8e03816` sobre main a29e21b (2026-11-30), sin fusionar. No se corrió en SQL Server (T-59a). El 16 (D-140a) ya lo lista en su orden de ejecución.
