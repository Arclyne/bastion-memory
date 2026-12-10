---
tipo: tarea
id: T-99j
fecha: 2026-12-09
autor: jose
estado: pendiente
grupo: construir
---
# T-99j · Quitar de los contratos los números que el cliente ya no muestra
- origen: sección «Not in this PR» del PR Arclyne/bastion#91 ([[T-98j-decir-menos-en-los-mensajes-del|T-98j]]). Propuesta de Claude, sin aprobar.
- lo que se sabe (revisado el 2026-12-09 en la rama `generic-client-messages`): ninguna pantalla lee ya estos datos, pero el servidor los sigue mandando:
  - `RemainingAttempts` en `LoginCodeRejectedFault` y `TwoFactorRejectedFault` (intentos que quedan del segundo factor);
  - `RetryAfterMinutes` en `GuestEntryRejectedFault` (el cliente solo lo escribe en su bitácora);
  - `CurrentTermsVersion` en `RegistrationRejectedFault` y `RemainingWaitMinutes` en `ReportRejectedFault`;
  - las sesiones cerradas al cambiar la contraseña (llegan a `PasswordChangedEventArgs.ClosedSessionCount`).
- se quedan: `LockMinutes` (lo usan «Cuenta bloqueada por N minutos» y el bloqueo del segundo factor) y la espera de los códigos de sala (la ventana de unirse la usa para volver a activar «Entrar»).
- porqué: quien prueba el sistema puede leer esos datos en la respuesta aunque el juego no los muestre; es el mismo criterio de [[D-296j-la-propuesta-de-mensajes-del-cliente|D-296j]].
- hecho cuando: los datos salen de los contratos, del servidor y del cliente con sus pruebas y probados en el juego, o José decide dejarlos en una decisión.
- bloqueada por: la aprobación de José; conviene después de fusionar el PR #91. Cambia contratos, así que servidor y clientes se actualizan juntos.
