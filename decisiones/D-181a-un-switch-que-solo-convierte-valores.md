---
tipo: decision
id: D-181a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-181a · Un switch que solo convierte valores se escribe como expresión
- sobre: 4.3.2, E-45, D-168a
- Angel decidió (2026-12-04): cuando cada rama de un `switch` solo convierte el valor en otro, se escribe como expresión (`valor switch { … }`) y la rama `_` hace de `default`; si alguna rama ejecuta acciones, se queda como instrucción. Un valor que el método nunca debe recibir se nombra en su propia rama con su `throw` (caso `StandingResult.StillPlaying` en `MatchEndText.DescribeFinalResult`). IDE0066 lo revisa en la compilación.
- porqué: Qodana marcó 34 notas «Replace switch statement with switch expression» en el PR #69. La expresión deja el `return` una vez y cada rama se lee como «esto se convierte en esto»; la E-45 se cumple con `_ => throw`. Como expresión, IDE0072 exige nombrar cada valor del enum, lo que destapó 4 enums con un valor `None` centinela (ver la decisión siguiente).
- descartado: dejar todo como instrucción.
- código: `dotnet format` convirtió 71 `switch` en 37 archivos (327 líneas menos). La 4.3.2 y la E-45 llevan la frase nueva y sus dos ejemplos correctos pasan a expresión. Commit bbd8554.
- dónde vive: rama `qodana-review-fixes`, PR #70.
