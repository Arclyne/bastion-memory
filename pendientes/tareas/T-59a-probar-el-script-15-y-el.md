---
tipo: tarea
id: T-59a
fecha: 2026-11-30
autor: angel
estado: pendiente
grupo: probar
---
# T-59a · Probar el script 15 y el reporte en SQL Server
- hecho cuando: 
- bloqueada por: 
- avance (2026-11-30): Angel corrió el 15 una vez en su base, que ya tenía el 16, sin errores (solo «Changed database context to 'Bastion'»). Comprobado ese día: `Report.RoomId` y `Report.SanctionId` existen, ya no hay `ModeratorId` en `Report` ni en `Sanction`, `ModerationLog.ModeratorId` acepta nulo y `Report` solo tiene `ATTENDED` (3) y `PENDING` (2). Falta: confirmar que `Sanction.SanctionType` quedó calculada, correrlo una segunda vez y probar los tres strikes con el juego abierto.
- avance (2026-11-30, prueba en vivo sobre main f7aa741 con 4 clientes): los tres strikes funcionan de punta a punta. Strike 1: sanción CHAT 24 h y el chat dice que está silenciado; un segundo reporte en la misma sala da «Ya lo reportaste». Strike 2: suspensión de 7 días, sesión cerrada con `SANCTION`, login bloqueado; al vencer, el login la levanta (D-145a). Strike 3: baneo permanente, cuenta `BANNED`, `ModerationLog` escrito, reportes `ATTENDED` con su `SanctionId`. Sin errores en el log. Hallazgos: D-152a, D-153a, T-67a, T-68a. Sigue faltando: confirmar `Sanction.SanctionType` calculada, correr el 15 una segunda vez, el límite de `ReportPolicy.MaximumReportsPerPeriod` y que un invitado no ve «Reportar».
