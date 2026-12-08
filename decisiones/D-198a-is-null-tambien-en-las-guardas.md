---
tipo: decision
id: D-198a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-198a · is null también en las guardas de un valor nullable
- sobre: D-185a, E-50 (4.7.1); grupo High «Use null check pattern instead of a type check succeeding on any not-null value» del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-03): D-185a vale también en las cláusulas de guarda. Un valor que ya es del tipo y solo puede ser nulo se comprueba con `is null` (o `is not null`) y se lee después con `.Value`, aunque la revisión de José escribió `is not DateTime requestedAt` como guarda correcta y la primera frase de E-50 permite `is not Tipo nombre` en una guarda. Se aplicó a los 49 casos (40 guardas y 9 condiciones), 29 archivos.
- porqué: una sola forma en todo el código; `is not DateTime x` sobre un `DateTime?` parece una comprobación de tipo y solo descarta el nulo.
- Claude eligió (sin aprobar): se lee la propiedad otra vez, sin variable nueva, como en D-185a. Excepción: en `TwoFactorSettingsViewModel.ConfirmCode` el campo `_pendingVerification` se copia a una variable local después de la guarda porque lo usa una lambda que corre tras un `await`.
- descartado: dejar las guardas como las escribió José (habría que precisar E-50 y bajar la regla); `is not { } x` (D-185a).
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: PR Arclyne/bastion#74 (rama `qodana-full-high`), abierto el 2026-12-03.
