---
tipo: decision
id: D-220a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-220a · Las excepciones de rechazo tienen un solo constructor con valor por omisión
- sobre: E-79; grupo Moderate «Replace overloads with optional parameters» (3) del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-04): `AccountRestrictedException`, `AuthenticatorCodeRejectedException` y `ReportRejectedException` quedan con un solo constructor cuyo número extra tiene valor por omisión (`NoLockMinutes`, `NoAttemptsLeft`, `NoWaitMinutes`).
- porqué: el constructor corto solo pasaba un cero fijo al largo; E-79 pide declarar solo los constructores que reciben los datos. De paso el `0` suelto de `ReportRejectedException` quedó con nombre.
- descartado: dejar los dos constructores.
- dónde vive: `src/Bastion.Server.Application/Accounts/` y `Moderation/ReportRejectedException.cs`, rama `qodana-full-moderate`. Compila sin advertencias y pasan las 2317 pruebas; no se probó en el juego.
