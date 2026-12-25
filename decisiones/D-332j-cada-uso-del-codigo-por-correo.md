---
tipo: decision
id: D-332j
fecha: 2026-12-24
autor: jose
estado: vigente
tema: seguridad
---
# D-332j · Cada uso del código por correo queda en AccessLog
- Jose decidió (2026-12-24, «Acepto lo recomendado» sobre `bastion2.0/context/revision-codigo-correo/revision-propuesta-2026-12-24.md`, pregunta 3, opción A): `AccessLog` con ocho resultados nuevos en `CK_AccessLog_Result` (script 22): `LOGIN_EMAIL_CODE_SENT`, `LOGIN_EMAIL_CODE_NOT_SENT`, `LOGIN_EMAIL_CODE_REJECTED`, `LOGIN_SUCCEEDED_BY_EMAIL`, `REMOVAL_EMAIL_CODE_SENT`, `REMOVAL_EMAIL_CODE_NOT_SENT`, `REMOVAL_EMAIL_CODE_REJECTED` y `TWO_FACTOR_DISABLED_BY_EMAIL`.
  - cada código equivocado del correo deja su fila; los dos primeros de la app siguen sin dejarla;
  - log4net solo recibe el resultado y la cuenta, nunca el código, su resumen, el token ni el correo; cuando el correo no sale, una sola línea `Error` con la excepción.
- porqué: `AccessLog` ya guarda cuenta, IP, hora y resultado de cada acceso (CU-01 POST-07).
- descartado: una tabla `EmailCodeLog` (opción B); solo `VerificationCode` y log4net (opción C); cinco valores genéricos sin distinguir entrar de quitar.
- dónde vive: sin código ([[T-100j-usar-y-quitar-el-segundo-factor|T-100j]]).
