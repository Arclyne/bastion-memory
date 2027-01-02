---
tipo: decision
id: D-360j
fecha: 2026-12-30
autor: jose
estado: vigente
tema: seguridad
---
# D-360j · Los cambios de contraseña rechazados quedan en el registro
- Jose aprobó (2026-12-30) anotar `PASSWORD_CHANGE_REJECTED` en el registro de accesos cuando la contraseña actual es correcta y la nueva se rechaza.
- porqué: con una sesión ajena se podía comprobar una contraseña sin dejar rastro.
- pide el script `26_record_rejected_password_changes.sql`, corrido solo en la base de Jose. Sin él, el cambio correcto funciona, pero el rechazo dice «No pudimos confirmar el cambio».
- dónde vive: PR Arclyne/bastion#125, fusionado el 2027-01-02. Detalle en `bastion2.0/context/revision-contrasena/07-lote-5-codigo.md`.
