---
tipo: decision
id: D-338j
fecha: 2026-12-24
autor: jose
estado: vigente
tema: construir
---
# D-338j · Los tipos del correo se mueven a Application/Mail
- Jose decidió (2026-12-24, «Acepto lo recomendado» sobre `bastion2.0/context/revision-codigo-correo/revision-propuesta-2026-12-24.md`, decisión nueva 3, opción A): en el lote 3 del código por correo, `IVerificationEmailSender`, `VerificationEmail`, `VerificationEmailException` y el enum nuevo `VerificationEmailKind` pasan de `Bastion.Server.Application/Registrations` a `Bastion.Server.Application/Mail`. Cambia el espacio de nombres en `AccountRegistrationService`, `FolderVerificationEmailSender`, `SmtpVerificationEmailSender`, `VerificationEmailComposer`, `AdaptersRegistration` y `TestAccountRegistrationService`. El Host no los usa.
- porqué: el verificador (`Accounts/TwoFactor`) usaría los tipos del correo y `Registrations` ya usa `Accounts`; las dependencias entre carpetas quedan en un solo sentido ([[D-304a-accounts-de-application-se-parte-en|D-304a]]).
- descartado: dejarlos en `Registrations` y aceptar el ciclo.
- dónde vive: sin código ([[T-100j-usar-y-quitar-el-segundo-factor|T-100j]]).
