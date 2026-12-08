---
tipo: decision
id: D-228a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-228a · Los últimos Low se cambian o entran a la línea base
- sobre: D-223a; grupos Low del análisis completo de Qodana (main 1ada119): «Do not use Enumerable methods on indexable collections» (3), «Avoid using 'Enumerable.Any()'» (1), «Duplicated sequential 'if' branches» (2), «Replace if statement with null-propagating code» (2), «Convert extension methods to extension block» (2), «Replace auto-property with computed property» (1) y «Do not ignore method results» (1)
- Angel decidió (2026-12-04):
  - las listas se leen sin LINQ: `AccountRegistrationService.FindPendingCode` usa `Count == 0` y `[0]`, y dos pruebas usan `[0]` (commit 30f2c9f);
  - los dos `if` seguidos que dan la misma respuesta se unen: `ProfilePolicy.FindLinkDefect` (dirección no absoluta o no http/https, los dos `NotWebAddress`) y `MatchAbandonmentViewModel` (Elo inicial o final desconocido, el mismo aviso) (commit 1b2a9ac);
  - se quedan y entran a la línea base: la guarda de `ShapeFactory.HidePart` y la del fake de amistades (sin la asignación `?.=` de C# 14), los métodos `this IServiceCollection` de `AdaptersRegistration` y `ServiceRegistration` (sin bloque `extension`), `LanguageCatalog.Default { get; } = English` y la lambda de `Assert.Throws` en `TestVerificationCode` (falso positivo).
- porqué: indexar una lista es más directo que pasar por LINQ; los dos pares de `if` responden lo mismo a la misma pregunta. Lo nuevo de C# 14 no se mete para uno o dos lugares (igual que D-223a con `field`), y los demás no cambian nada.
- descartado: dejar `First()`/`Any()` y los `if` separados; usar `?.=` y bloques `extension`.
- dónde vive: rama `qodana-full-moderate` de Arclyne/bastion. Compila sin advertencias y pasan las 2317 pruebas; no se abrió el juego (falta ver el aviso de abandono sin Elo y el rechazo de un enlace de perfil).
- ampliada (2026-12-04): Angel decidió que el aviso nuevo «Replace if statement with null-propagating code» del PR #74 en `Account.IsTimeStepUsed` también se queda y entra a la línea base. Apareció al cambiar la guarda a `is null` y `.Value` (D-185a); la forma propuesta, `return timeStep <= LastTwoFactorTimeStep;`, depende de que comparar con `null` dé `false` y esconde la revisión del `null`.
