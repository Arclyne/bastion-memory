---
tipo: decision
id: D-341j
fecha: 2026-12-24
autor: jose
estado: vigente
tema: construir
---
# D-341j · Los datos con token y código son clases selladas
- Jose decidió (2026-12-24, «Acepto lo recomendado» sobre `bastion2.0/context/revision-codigo-correo/revision-propuesta-2026-12-24.md`, decisión nueva 6, opción A): `VerificationAnswer` pasa de `record` a `sealed class` con `Equals` y `GetHashCode` sobre sus datos en el lote 3, que ya lo toca para renombrar `AuthenticatorCode` a `Code`. `RequestedEmailCode` y `EnteredEmailCode` nacen igual. Con la igualdad, las pruebas del Host que comparan respuestas siguen con una sola aserción.
- porqué: estándar v2.8 §2.8.1, excepción: un `record` escribe sus datos en su `ToString`, y el token del paso y el código son datos sensibles.
- descartado: arreglar ya los otros dos huecos del paso (quedan en [[T-109j-cerrar-dos-huecos-del-paso-del|T-109j]]); no tocar ninguno.
- dónde vive: sin código ([[T-100j-usar-y-quitar-el-segundo-factor|T-100j]]).
