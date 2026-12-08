---
tipo: decision
id: D-206a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-206a · Lo que pide el estándar o la guía de .NET se queda aunque nadie lo use
- sobre: E-79, D-199a; grupo Moderate «Type member is never used (non-private accessibility)» del análisis completo de Qodana (main 1ada119), subgrupos 3a y 3d
- Angel decidió (2026-12-03):
  - Los 47 constructores de excepciones que nadie llama se quedan: E-79 pide los tres constructores de CA1032 en toda excepción propia sin datos.
  - El `get` de `AvatarView.Photo` se queda: la guía de diseño de .NET (CA1044) desaconseja una propiedad con solo `set`, e `IconId`, a su lado, tiene las dos partes.
  - La regla sigue activa; estos 48 hallazgos entran a la línea base de Qodana Cloud cuando se fije (D-199a).
- porqué: el estándar va antes que Qodana (D-006a). Angel preguntó qué ventaja tienen los constructores; se le explicó que dan el mismo uso que cualquier excepción de .NET y que el de `(message, innerException)` sirve para envolver la falla original (E-71); en Bastión la ventaja práctica es poca y el costo también.
- descartado: excluir la inspección en los `*Exception.cs` (escondería otro código muerto en esos archivos); cambiar `Photo` por un método `ShowPhoto`.
- dónde vive: sin cambio de código.
