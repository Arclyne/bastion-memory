---
tipo: decision
id: D-224a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-224a · Los bloqueos usan Lock y el cierre SMTP respeta el plazo
- sobre: grupos Moderate «Change lock field type to 'System.Threading.Lock'» (1) y «Method supports cancellation» (1) del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-04): `GuestEntryService._entryLock` pasa de `object` a `Lock`, como los otros cinco bloqueos del servidor, y `SmtpVerificationEmailSender.RunSmtpSession` le pasa `deadline.Token` a `Disconnect`, como ya hacía con `Connect`, `Authenticate` y `Send`.
- porqué: los seis bloqueos quedan iguales y `Lock` dice para qué es el campo; el cierre de la sesión SMTP también respeta el plazo de entrega.
- descartado: dejar el `object`; confiar solo en `client.Timeout` para el cierre.
- dónde vive: rama `qodana-full-moderate` de Arclyne/bastion. Compila sin advertencias y pasan las 2317 pruebas; no se probó un envío real de correo.
