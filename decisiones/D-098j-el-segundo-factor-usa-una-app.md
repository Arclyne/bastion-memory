---
tipo: decision
id: D-098j
fecha: 2026-11-27
autor: jose
estado: reemplazada en parte por D-330j
tema: seguridad
---
# D-098j · El segundo factor usa una app autenticadora en una pantalla aparte
- Jose decidió (2026-11-27):
  - El segundo factor (CU-01 FA-10, CU-05, CU-06) usa una app autenticadora como Google Authenticator. Los códigos son TOTP según el RFC 6238, y la cuenta se liga escaneando un QR `otpauth://`.
  - El código se escribe en una pantalla propia, después de la contraseña. Esa pantalla no aparece si la cuenta no tiene el segundo factor.
  - Desactivar (CU-06) también va en dos pasos, contraseña y luego código, y no pide código si ya estaba desactivado.
  - Hay tres códigos y no se confunden:
    - el código de sala (`IRoomCodeGenerator`);
    - los 6 dígitos de la app (`AuthenticatorCodePolicy.CodeLength`);
    - el token de verificación interno, que une los dos pasos y vive en `VerificationCode` con propósito `TWO_FACTOR`.
- porqué: la app genera los códigos en el teléfono, así que el servidor no tiene que enviarlos. El proyecto no tiene servicio de correo.
- Claude eligió (sin aprobar), y José lo revisó por capas antes del commit:
  - TOTP y Base32 escritos en el proyecto;
  - la clave guardada cifrada con AES-GCM, con la llave en user-secrets `Security:TwoFactorKey`;
  - el QR dibujado con QRCoder.
- descartado: códigos de prueba enviados por el servidor, que es lo que todavía describen los textos de CU-01, CU-05 y CU-06 en `requisitos-bastion` (ver la tarea de esos textos).
- dónde vive: PR Arclyne/bastion#42, rama `feature/two-factor`, sin fusionar. El detalle y la prueba en vivo están en el `LEEME.md` de `propuesta-segundo-factor/`, fuera del repo.
