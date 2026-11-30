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
