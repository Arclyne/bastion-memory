---
tipo: decision
id: D-178a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-178a · Se construye con new() cuando el tipo ya está a la izquierda
- sobre: 3.4.1, E-38, E-92
- Angel decidió (2026-12-04):
  - Cuando el tipo ya está escrito a la izquierda (campo, propiedad, variable con tipo explícito o elemento de una colección con tipo declarado), se construye con `new(...)`.
  - Las variables locales siguen con `var x = new Tipo(...)`.
  - La compilación lo verifica con IDE0090.
- porqué: Qodana marcó 278 notas «Use preferred style of 'new'» en el PR #69. Las convenciones de C# de Microsoft aceptan `var x = new T()` y `T x = new()`, no el tipo en los dos lados. El estándar ya usaba `new()` en el ejemplo de la 2.6.
- descartado: escribir siempre el tipo en los dos lados.
- Claude eligió (sin aprobar):
  - `.editorconfig` declara `csharp_style_implicit_object_creation_when_type_is_apparent = true:warning`, `IDE0090` como aviso y `resharper_object_creation_when_type_evident = target_typed`.
  - `dotnet format` cambió 507 sitios. IDE0090 no toca los elementos de colección, y ReSharper sí; 58 se cambiaron con un script, solo donde el elemento es del mismo tipo que la colección.
  - En la 3.4.1 y la E-38 se agregó una frase, más un ejemplo con `Player _host = new("Alice")`.
- pendiente: el ejemplo de la 2.6 (`List<Player> _connectedPlayers = new();`) choca con la E-92, que pide `[]` para colecciones. El LaTeX y el PDF no tienen la frase nueva.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- aplicación (2026-12-03, análisis completo de Qodana en main 1ada119): IDE0090 no revisa los inicializadores de propiedades; quedaban 135 `{ get; } = new Tipo(...)` y 1 elemento de colección en pruebas, y se pasaron a `new(...)` sin cambiar la regla. Compila con 0 avisos y pasan las 2,317 pruebas. Rama `qodana-full-moderate`.
- dónde vive: rama `qodana-review-fixes`, PR #70.
