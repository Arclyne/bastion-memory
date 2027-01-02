---
tipo: decision
id: D-358j
fecha: 2026-12-30
autor: jose
estado: vigente
tema: seguridad
---
# D-358j · El cambio de contraseña se guarda en un solo paso
- Jose aprobó (2026-12-30) el lote 3 de la revisión de CU-04:
  - la contraseña, el cierre de las demás sesiones y su registro se guardan juntos o no se guardan;
  - antes de abrir una sesión, el inicio de sesión vuelve a mirar si la contraseña cambió mientras la revisaba;
  - acertar la contraseña en Ajustes borra los errores anteriores de la cuenta.
- porqué: quien usaba la contraseña anterior podía quedarse dentro si entraba en el mismo instante del cambio.
- dónde vive: PR Arclyne/bastion#125, fusionado el 2027-01-02. Detalle en `bastion2.0/context/revision-contrasena/05-lote-3-codigo.md`.
