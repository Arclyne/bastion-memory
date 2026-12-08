---
tipo: decision
id: D-199a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-199a · El private set que solo escribe EF se queda
- sobre: E-24, D-194a; grupo High «Auto-property accessor is never used (private accessibility)» del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-03): los 17 `private set` de entidades que guarda EF se quedan como están y la regla sigue activa: 14 ids, el `MatchId` de `Move`, `Participation` y `DrawOffer`, `BannedWord.Scope` y `Sanction.RevokedAt`. Nuestro código no los asigna; los escribe EF por reflexión (el id al insertar, lo demás al leer la fila).
- porqué: el aviso no es un error; quitar el `set` obliga a comprobar el mapeo de EF de cada propiedad contra la base, mucho riesgo por un aviso. Consistente con D-194a.
- línea base: resuelto en D-229a (PR #77).
- descartado: `{ get; }` sin `set`; excluir la regla en `src/Bastion.Domain`.
- dónde vive: sin cambio de código.
