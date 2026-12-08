---
tipo: decision
id: D-201a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-201a · Las comprobaciones de nulo en la frontera con Gum se quedan
- sobre: D-195a; grupos High «Expression is always 'true' or 'false' according to nullable reference types' annotations» (15), «'??' condition is never null» (1) y «Conditional access qualifier expression is not null» (1) del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-03): los 17 se quedan como están.
  - 16 setters de view models del cliente (`if (value is null || !Set(value))`, `value ?? string.Empty`): Gum escribe en ellos por reflexión desde un enlace y puede mandar `null` aunque el tipo no lo admita; el compilador no ve esa entrada.
  - `DrawOfferRejectedException`: `rejection?.Reason` en la llamada a `base(...)` corre antes de `ThrowIfNull`; sin `?.` un `null` daría `NullReferenceException` antes de la guarda.
- porqué: defienden una entrada que el análisis de nulos no ve. No se comprobó abriendo el juego que Gum mande `null`.
- descartado: declarar las propiedades enlazadas como anulables (el `?` se propaga por el cliente); quitar las comprobaciones (riesgo de que el juego truene).
- pendiente: entran a la línea base de Qodana Cloud al terminar la auditoría (D-199a).
- dónde vive: sin cambio de código.
