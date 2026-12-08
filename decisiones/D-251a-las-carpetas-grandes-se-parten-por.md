---
tipo: decision
id: D-251a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: arquitectura
---
# D-251a · Las carpetas grandes se parten por subfuncionalidad, no por tipo de archivo
- sobre: organización de carpetas de todos los proyectos (SAD §4.1 «Convención», SAD ADR-008, E-55, E-58); primer caso `Bastion.Server.Application/Matches`
- Angel decidió (2026-12-04): el código sigue agrupado por funcionalidad. Cuando una carpeta crece tanto que ya no se lee de un vistazo, se divide por subfuncionalidad con su namespace (E-58), nunca por tipo de archivo (`Enums`, `Exceptions`, `Models`) ni juntando enums y excepciones en el archivo de su dueño (rompería E-55). Primer caso: `Server.Application/Matches` (45 archivos) queda en `Moves`, `Draws`, `Connection`, `Clock`, `Abandonment` y `Closure`; en la raíz se quedan los tipos que comparten (`IMatchRepository`, `MatchRepositoryException`, `IMatchGate`, `MatchGate`, `MatchNotJoinedException`).
- porqué: el eje de cambio es la funcionalidad (lo que cambia junto vive junto, SAD ADR-008); «Enums» no es una responsabilidad, que es lo que pide E-58, y separaría un enum de su excepción (`FriendshipRejection` y `FriendshipRejectedException`). Cómo leer una carpeta: se entra por `I*Service`, se sigue a `*Service` y lo demás es apoyo (puertos `I*Repository`/`I*Notifier`, records, enums, `*Exception`). Fable (asesor) coincidió.
- descartado: subcarpetas por tipo; juntar enums y errores en un archivo; anidar en el IDE con `DependentUpon`; `Ports` como subcarpeta (saca pocos archivos y no resuelve la queja).
- Claude eligió (sin aprobar): los nombres de las subcarpetas; dejar `Clock` y `Abandonment` como carpetas de 2 archivos por consistencia; no mover todavía las pruebas de `Bastion.Server.Application.Tests/Matches` (otro hilo las está editando).
- pendiente: revisar después `Domain/Matches` (38), `Server.Application/Accounts` (34) y `Rooms` (33). Aparte: el estándar dice que la compilación verifica IDE0130 y CA1034, pero no están configurados en `.editorconfig` ni en los `.props`; sin comprobar compilando.
- dónde vive: rama `split-matches-folder`, commit af06b6f sobre main 6a82b78 (PR #85), fusionada en main con el PR #87 (2026-12-08). 40 archivos movidos y using ajustados en 31 más. Compila `Bastion.Server.Host` sin avisos y pasan las 779 pruebas de `Bastion.Server.Application.Tests`. El worktree `~/RiderProjects/Bastion-split-matches` del Mac quedó con los mismos cambios en el índice (el commit se hizo desde la nube porque el disco del Mac se llenó).
