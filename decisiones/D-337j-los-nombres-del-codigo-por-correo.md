---
tipo: decision
id: D-337j
fecha: 2026-12-24
autor: jose
estado: vigente
tema: nombres
---
# D-337j · Los nombres del código por correo siguen los del registro
- Jose decidió (2026-12-24, «Acepto lo recomendado» sobre `bastion2.0/context/revision-codigo-correo/revision-propuesta-2026-12-24.md`, decisión nueva 2, opción A):
  - `TwoFactorVerifier.SendEmailCode`, `SendLoginEmailCode`, `SendRemovalEmailCode`, `CompleteLogInWithEmailCode` y `CompleteDisablingWithEmailCode`;
  - una sola falla con motivo: `EmailCodeNotSentFault` con `EmailCodeNotSentReason` (`TooSoon`, `DeliveryFailed`), y `EmailCodeNotSentException` en la aplicación y en la red;
  - `EmailCodeRequest` pasa a `RequestedEmailCode` (estándar v2.8 §2.14.4) y la respuesta de la aplicación es `EnteredEmailCode`.
- porqué: coinciden con el registro (`SendVerificationCode`, `ResendVerificationCode`, `RecordVerificationSent`) y con el botón «Enviar un código a mi correo»; §9.6.2 de la v2.8 pide agrupar motivos parecidos en una falla.
- pendiente: que Angel confirme que cumplen [[D-315a-los-nombres-del-codigo-no-dicen|D-315a]] antes del lote 3 ([[Q-26j-los-send-del-codigo-por-correo|Q-26j]]).
- descartado: el verbo `Issue` («issue» suelto se lee como «problema»); copiar el registro con `NotSent` dentro de la respuesta (choca con §9.6.2 de la v2.8).
- dónde vive: sin código ([[T-100j-usar-y-quitar-el-segundo-factor|T-100j]]).
