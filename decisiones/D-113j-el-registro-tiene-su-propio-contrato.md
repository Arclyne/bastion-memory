---
tipo: decision
id: D-113j
fecha: 2026-11-28
autor: jose
estado: vigente
tema: red
---
# D-113j · El registro tiene su propio contrato en la red
- Jose decidió:
  - (2026-11-27, opción D1) El registro usa el contrato `IRegistrationService` en su propio endpoint `registrations`, con `Register`, `VerifyEmail` y `ResendVerificationCode`.
  - Sus fallas son `RegistrationRejectedFault` (lleva la versión vigente de los términos), `EmailVerificationRejectedFault` y `EmailVerificationResendThrottledFault` (con `RetryAfterSeconds`).
  - (2026-11-27, lote 4) La fecha de nacimiento viaja como `DateTime?`, porque Contracts es netstandard2.0. El Host la pasa a `DateOnly`, y una fecha vacía o con hora la rechaza AgePolicy.AgeLimit.
  - En Application el servicio es `IAccountRegistrationService`.
- descartado: agregar las operaciones a `IAccountService`.
- dónde vive: PR Arclyne/bastion#44 (`Bastion.Contracts.Registrations`, `Bastion.Server.Host.Registrations`).
