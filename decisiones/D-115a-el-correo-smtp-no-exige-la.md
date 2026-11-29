---
tipo: decision
id: D-115a
fecha: 2026-11-29
autor: angel
estado: vigente
tema: seguridad
---
# D-115a · El correo SMTP no exige la consulta de revocación del certificado
- Angel decidió (2026-11-29, al probar el registro con Gmail): `SmtpVerificationEmailSender` apaga `CheckCertificateRevocation` de MailKit. La conexión sigue cifrada y el certificado del servidor de correo se sigue validando; solo deja de exigirse la consulta de revocación.
- porqué: en la Mac de Angel, MailKit rechazó el certificado de `smtp.gmail.com` con «An incomplete certificate revocation check occurred»; el registro y los reenvíos fallaron (`RegistrationMailFailed`, cuenta 36, log del servidor del 2026-11-29). La prueba del 2026-11-28 usó el modo carpeta, que no abre conexión (D-111j).
- Angel decidió también (2026-11-29) que quede apagada siempre, sin opción en la sección `Mail`; descartó hacerla configurable. Es la salida que documenta MailKit cuando los servidores de revocación no responden.
- descartado: aceptar cualquier certificado (`ServerCertificateValidationCallback` que devuelve `true`), porque quitaría la validación entera.
- probado: con el arreglo, Angel recibió el código en Gmail por `smtp.gmail.com` (587, StartTls) el 2026-11-29.
- abierto: José no lo ha visto.
- dónde vive: PR Arclyne/bastion#45, rama `fix-smtp-revocation-check`, commit `b9c6acf` (`Bastion.Server.Adapters.Mail`).
