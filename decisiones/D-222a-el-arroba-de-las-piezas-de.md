---
tipo: decision
id: D-222a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-222a · El arroba de las piezas de la expresión regular del correo se queda
- sobre: grupo Moderate «Redundant verbatim string prefix» (2) del análisis completo de Qodana (main 1ada119); piezas de la expresión regular del correo en `AccountPolicy`
- Angel decidió (2026-12-04): las tres piezas conservan el `@` y los dos avisos entran a la línea base.
- porqué: las tres se ven iguales, y si alguien agrega un `\` después no se rompe.
- descartado: quitar el `@` de las dos piezas que no tienen `\`.
- dónde vive: sin cambio de código.
