---
tipo: decision
id: D-182a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: dominio
---
# D-182a · Un resultado sin rechazo es null, no un valor None del enum
- sobre: D-168a, E-45, E-75
- Angel decidió (2026-12-04): un rechazo con motivo `None` no es un rechazo. `WallPolicy.FindRejection`, `Match.FindWallRejection` y `Match.FindDrawOfferRejection` devuelven `null` cuando no hay rechazo, y `ProfilePolicy.FindLinkDefect` devuelve `null` cuando el enlace no tiene defecto. `WallRejectionReason`, `DrawOfferRejectionReason` y `LinkDefect` pierden `None`; `WallRejection.None` y `DrawOfferRejection.None` desaparecen.
- porqué: al pasar los traductores a `switch` como expresión, IDE0072 pidió nombrar `None`, un valor que esos métodos nunca reciben. Es el caso de la D-168a: se arregla en el diseño para que cada `switch` nombre todos sus valores y el compilador avise si un enum crece.
- Claude eligió (sin aprobar): las pruebas comparan con `rejection?.Reason` y `Assert.Null`; dos pruebas `…_ReturnsNone` pasan a `…_ReturnsNoDefect`; el cliente usa `defect is LinkDefect foundDefect` (E-50). El contrato no cambió (sus enums nunca tuvieron `None`).
- código: commits e74ec05 (muro), 4439301 (empate) y 4c8bcd3 (enlace). Compila con 0 avisos y pasan las 2,317 pruebas. No se abrió el juego: falta probar la vista previa del muro y el aviso de enlaces inválidos.
- dónde vive: rama `qodana-review-fixes`, PR #70 (subida).
