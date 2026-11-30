---
tipo: decision
id: D-145a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: reglas
---
# D-145a · El login levanta la suspension vencida
- Claude eligió (sin aprobar): al iniciar sesión, si la cuenta está `Suspended` y ya no tiene una sanción de cuenta vigente, `LoginService` la regresa a activa (`Account.LiftSuspension`) antes de revisar el estado.
- porqué: no hay tarea programada que levante suspensiones y el caso pide que la suspensión dure 7 días.
- descartado: un trabajo periódico en el servidor.
- dónde vive: `LoginService.IsSuspensionOver`; PR Arclyne/bastion#53, rama `report-player`, commit `8e03816` sobre main a29e21b (2026-11-30), sin fusionar.
