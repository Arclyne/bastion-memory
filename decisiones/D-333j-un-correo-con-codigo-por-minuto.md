---
tipo: decision
id: D-333j
fecha: 2026-12-24
autor: jose
estado: vigente
tema: seguridad
---
# D-333j · Un correo con código por minuto por cuenta
- Jose decidió (2026-12-24, «Acepto lo recomendado» sobre `bastion2.0/context/revision-codigo-correo/revision-propuesta-2026-12-24.md`, pregunta 4, opción A): se puede pedir un código por correo una vez por minuto por cuenta, con la misma marca `Account.LastVerificationSentAt` del registro, que se deshace si el envío falla. El intervalo será una propiedad nueva, `EmailCodeInterval`, de la política de códigos de verificación: una constante de minutos con su propiedad, como `ResendInterval`. No existe todavía en el código.
- porqué: CU-01 FA-13 ya pedía sesenta segundos entre reenvíos del código del segundo factor. Cada correo exige la contraseña correcta y no da intentos extra.
- descartado: cada cinco minutos, como el registro (opción B); además un tope de cinco por hora (opción C).
- dónde vive: sin código ([[T-100j-usar-y-quitar-el-segundo-factor|T-100j]]).
