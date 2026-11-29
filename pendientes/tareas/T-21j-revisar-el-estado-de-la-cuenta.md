---
tipo: tarea
id: T-21j
fecha: 2026-11-27
autor: jose
estado: pendiente
grupo: construir
---
# T-21j · Revisar el estado de la cuenta entre los dos pasos del inicio de sesión
- hecho cuando: `CompleteLogIn` vuelve a revisar `AccountStatus` (pendiente, suspendida, baneada, borrada) antes de abrir la sesión, y no solo el bloqueo por intentos.
- bloqueada por: nada; falta decidir qué responde si el estado cambió entre los dos pasos.
