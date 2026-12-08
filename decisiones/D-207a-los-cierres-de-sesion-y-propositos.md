---
tipo: decision
id: D-207a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: alcance
---
# D-207a · Los cierres de sesión y propósitos fuera del alcance salen del código y de la base
- sobre: D-140a, SAD R-09; subgrupo 3b del grupo Moderate «Type member is never used (non-private accessibility)» del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-03): salen `SessionCloseReason.RemoteLogout` y `AccountDeleted` (sesiones activas, DES-04, y borrar la cuenta están fuera del alcance) y `VerificationPurpose.PasswordReset` (recuperar contraseña, fuera del alcance por D-140a). El script `database/18_remove_unused_close_reasons.sql` borra las filas de prueba que los usan (sesiones 3 y 11 de `03`, códigos 11, 16 y 17) y rehace `CK_Session_CloseReason` y `CK_VerificationCode_Purpose` sin esos valores, como hizo `16` con `EMAIL_CHANGE`.
- porqué: el código no los usa y la base los aceptaba. El servidor lee esas columnas como enum (`UpperSnakeCaseEnumConverter` usa `Enum.Parse`), así que una fila con un valor quitado haría fallar la lectura; por eso el script borra las filas y hay que correrlo antes de levantar un servidor de esta versión.
- Claude eligió (sin aprobar): borrar las filas de prueba en lugar de cambiarles el valor; no tocar el CHECK de `AccessLog.Result` (no es un enum del código, igual que en D-140a); no editar `02` ni `03`, que siguen nombrando los valores quitados.
- descartado: quitar los valores solo del enum (la base aceptaría valores que el código no conoce); dejarlos en la línea base.
- código: compila con 0 avisos y pasan las 2,317 pruebas. El script no se ha corrido (T-83a).
- dónde vive: rama `qodana-full-moderate`, sin PR todavía.
