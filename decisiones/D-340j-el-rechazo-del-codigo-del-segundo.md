---
tipo: decision
id: D-340j
fecha: 2026-12-24
autor: jose
estado: vigente
tema: nombres
---
# D-340j · El rechazo del código del segundo factor deja de decir autenticador
- Jose decidió (2026-12-24, «Acepto lo recomendado» sobre `bastion2.0/context/revision-codigo-correo/revision-propuesta-2026-12-24.md`, decisión nueva 5, opción A): en el lote 3, `AuthenticatorCodeRejectedException` pasa a `TwoFactorCodeRejectedException` y `AuthenticatorCodeRejection` a `TwoFactorCodeRejection`. Toca `AccountService`, `TwoFactorService`, `LoginTranslator` y `TwoFactorTranslator` del Host y sus pruebas. `LoginCodeRejectedFault` no cambia.
- porqué: el código equivocado del correo también la lanza, y el nombre diría «autenticador».
- descartado: dejar el nombre.
- dónde vive: sin código ([[T-100j-usar-y-quitar-el-segundo-factor|T-100j]]).
