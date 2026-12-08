---
tipo: tarea
id: T-67a
fecha: 2026-11-30
autor: angel
estado: pendiente
grupo: construir
---
# T-67a · Cerrar la sancion vencida y anotarla en el registro
- hecho cuando: al levantar una suspensión vencida en el login (D-145a), la `Sanction` deja de estar activa y queda una fila en `ModerationLog`.
- bloqueada por: 
- visto (2026-11-30): la sanción 2002 siguió con `IsActive` = 1 después de vencer y de que la cuenta volviera a `ACTIVE`, y no se escribió nada en `ModerationLog`. Si `IsActive` solo se usa junto con las fechas no afecta; no se revisó el código.
- avance (2026-11-30): construido en el PR Arclyne/bastion#59, fusionado en main a295e34 (D-154a). Falta correr `database/17_track_ended_sanctions.sql` (comando de D-141a) y probar en el juego que al entrar con la suspensión vencida se anote `SUSPENSION_LIFTED`; entonces se borra esta tarea.
