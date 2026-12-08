---
tipo: decision
id: D-217a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-217a · Las comparaciones con && y || no se unen en patrones
- sobre: E-50; grupos Moderate «Merge null/pattern checks into complex pattern» (6), «Merge null/pattern/value checks into 'or'/'and' patterns» (4) y «Merge sequential checks into single conditional access check» (1) del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-04): no se cambia ninguna de las 11. Los rangos (`port >= First && port <= Last`), las listas de valores (`x == A || x == B`), los tipos (`is FrameworkElement && is not ScreenView`) y las cadenas de nulos se quedan con `&&` y `||`, y entran a la línea base de Qodana Cloud.
- porqué: elección de Angel entre las opciones; Claude había recomendado aplicar los rangos y las listas de valores (`is >= A and <= B`, `is A or B`) y dejar los patrones de propiedades.
- descartado: unir rangos y listas de valores en patrones; aplicar también los patrones de propiedades (`is not { FriendCode: not null }`).
- dónde vive: sin cambio de código.
