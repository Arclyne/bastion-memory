---
tipo: decision
id: D-186a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-186a · Invertir if se decide caso por caso y queda como sugerencia
- sobre: 4.2.1, E-43, D-184a
- Angel decidió (2026-12-04): de las 14 notas «Invert 'if' statement to reduce nesting» del PR #69, solo se invierte `RegistrationViewModel.FindNextStep`, porque quita el `!`. Los otros 13 se quedan. `resharper_invert_if_highlighting` sigue en `suggestion`, no en none, porque en el IDE ayuda a ver guardas que faltan en precondiciones de entrada.
- porqué: ninguno de los 14 es una precondición de entrada. La 4.2.1 dice que fuera de ellas se decide caso por caso. Invertirlos agrega `continue` al final de los ciclos (4), deja el error como final normal del método (3) o solo cambia de lugar el `return` (6).
- descartado: invertir los 14; apagar la sugerencia.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- aplicación (2026-12-03, Angel, análisis completo de Qodana en main 1ada119): se revisaron las 61 notas de todo el código y no se invierte ninguna: 26 guardas que lanzan al final del método, 18 pasos opcionales antes del `return`, 8 traductores de fallas con variable de patrón, 6 `if` al final de un `void` y 3 dentro de ciclos. Entran a la línea base de Qodana Cloud (D-199a).
- dónde vive: rama `qodana-remaining-notes`, commit 8f42144, PR #73.
