---
tipo: decision
id: D-112j
fecha: 2026-11-28
autor: jose
estado: vigente
tema: datos
---
# D-112j · Los códigos del registro van en la tabla VerificationCode
- Jose decidió:
  - (2026-11-27, lote 3) El código es de VerificationCodePolicy.Length dígitos y se guarda como HMAC-SHA256 con la llave de user-secrets `Security:VerificationCodeKey`. Dura VerificationCodePolicy.RegistrationValidity y admite `VerificationCode.MaximumAttempts` intentos.
  - (2026-11-27, opción B1) El script `10_allow_repeated_registration_codes.sql` deja el hash único (`UX_VerificationCode_Link`) solo para `EMAIL_CHANGE`, porque dos cuentas pueden recibir el mismo código.
  - (2026-11-27, propuesta P-7 del lote 3) Pedir otro código reserva la hora de envío en `Account.LastVerificationSentAt`, que es marca de concurrencia; si el correo no sale, vuelve la hora anterior.
  - (2026-11-28, al unir con main) El registro usa la entidad `VerificationCode`, sus enums y su repositorio del segundo factor, con propósito `REGISTRATION`; las copias del registro se quitaron. `Status` y `Attempts` pasan a ser marcas de concurrencia, también para el segundo factor.
  - (2026-11-28) Nombres nuevos de esa unión: `AddBastionVerificationCodes`, `Program.GetSecurityKey` (reemplaza a `GetTwoFactorKey`), `ListPendingRegistrationCodes` y el ayudante de prueba `IssueRegistrationCode`.
- porqué: CU-02 guarda solo el resumen del código (RN-11), y un hash sin llave de seis dígitos se adivina probando el millón de códigos.
- dónde vive: PR Arclyne/bastion#44.
