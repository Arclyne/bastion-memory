---
tipo: decision
id: D-099j
fecha: 2026-11-27
autor: jose
estado: vigente
tema: seguridad
---
# D-099j · Con segundo factor, el contador de fallos se reinicia al aceptar el código
- Jose decidió (2026-11-27):
  - Cuando la cuenta tiene el segundo factor, una contraseña correcta ya no reinicia `FailedLoginCount`. Solo se reinicia cuando el servidor acepta el código.
  - Agotar los intentos del código (`VerificationCode.MaximumAttempts`) cuenta como un intento fallido de inicio de sesión para el bloqueo escalonado (`LockoutPolicy`).
  - Esto cambia el paso 10 del FN de CU-01.
- porqué: así, adivinar la contraseña y luego fallar el código no deja el contador en cero.
- Claude eligió (sin aprobar), y José lo aprobó en la revisión del 2026-11-27:
  - un código repetido (de un paso ya aceptado) también gasta un intento;
  - si el último fallo bloquea la cuenta, la respuesta es el bloqueo con sus minutos.
- descartado: reiniciar el contador al aceptar la contraseña, como sin segundo factor.
- dónde vive: `TwoFactorVerifier` y `LoginService` en el PR Arclyne/bastion#42.
