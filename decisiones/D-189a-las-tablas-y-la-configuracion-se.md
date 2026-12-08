---
tipo: decision
id: D-189a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-189a · Las tablas y la configuración se quedan con su interfaz
- sobre: CA1859
- Angel decidió (2026-12-04): las 4 notas «Use concrete types when possible for improved performance» (CA1859) del PR #69 se quedan como están. `_rejectionsByReason` en `RoomContractTranslator` sigue como `IReadOnlyDictionary` y los 3 parámetros `IConfiguration` de `Program.cs` siguen igual. CA1859 queda como sugerencia, sin configurarla.
- porqué: la interfaz dice algo útil. En la tabla dice que es de solo lectura (hay 47 así), y en el arranque es la abstracción de configuración de .NET. La ganancia son nanosegundos, en código que corre una vez por mensaje de red o una vez al arrancar.
- descartado: `FrozenDictionary` en las 47 tablas (se puede retomar con la limpieza del centinela `(Enum)(-1)`); `Dictionary` y `ConfigurationManager`, que pierden la intención.
- dónde vive: sin cambio de código.
- ampliada (2026-12-04): Angel decidió que los 21 CA1859 del análisis completo de Qodana (main 1ada119) entran a la línea base de Qodana Cloud. Además de los ya vistos, entran cuatro nuevos por la misma razón: `CreateBadge` y `CreateCountBadge` regresan `Panel`, `ButtonSkin.FindText` regresa `TextRuntime` de Gum, `AccountRegistrationService.ListInvalidFields` regresa `IReadOnlyList` y una prueba de `TestLanguageService` recibe `ILanguageService`. Los `CreateVisual` regresan `GraphicalUiElement` porque así lo pide Gum (D-085a).
