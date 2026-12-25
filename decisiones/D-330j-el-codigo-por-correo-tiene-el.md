---
tipo: decision
id: D-330j
fecha: 2026-12-24
autor: jose
estado: vigente
tema: seguridad
---
# D-330j · El código por correo tiene el mismo nivel que el inicio de sesión
- Jose decidió (2026-12-24, «Acepto lo recomendado» sobre `bastion2.0/context/revision-codigo-correo/revision-propuesta-2026-12-24.md`, pregunta 1, opción A):
  - la app autenticadora sigue siendo el segundo factor; un código de 6 dígitos enviado al correo de la cuenta sirve como alternativa para entrar y para quitar la app;
  - el código solo existe con un paso `TWO_FACTOR` abierto: al entrar, después de la contraseña correcta; en Ajustes, con sesión y contraseña;
  - mismos tres intentos y mismo bloqueo del paso, un solo uso, guardado como HMAC como en el registro, mensajes genéricos y la dirección de correo nunca se muestra;
  - al activar la verificación no hay opción de correo.
- acepta el riesgo: quien tenga la contraseña y el correo puede entrar sin la app y quitarla.
- porqué: hoy quien pierde el teléfono pierde la cuenta. Cuando se decidió [[D-098j-el-segundo-factor-usa-una-app|D-098j]] el proyecto no enviaba correos; el registro ya los envía.
- descartado: quitar la app 24 horas después de pedirlo (opción B); códigos de respaldo al activar (opción C).
- reemplaza en parte: [[D-098j-el-segundo-factor-usa-una-app|D-098j]], en lo que descartaba los códigos enviados por el servidor.
- dónde vive: propuesta y revisión en `bastion2.0/context/revision-codigo-correo/`; sin código ([[T-100j-usar-y-quitar-el-segundo-factor|T-100j]]).
