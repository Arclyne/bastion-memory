---
tipo: decision
id: D-110j
fecha: 2026-11-28
autor: jose
estado: vigente
tema: interfaz
---
# D-110j · El código del registro se escribe en una pantalla de verificación
- Jose decidió (2026-11-28, lote 6 del registro):
  - Al crear la cuenta se abre «Verifica tu correo», con el código, «Reenviar código» y «Más tarde», que vuelve al inicio de sesión.
  - Iniciar sesión con una cuenta pendiente abre esa pantalla con el identificador escrito (CU-01 FA-08), en lugar del aviso que había.
  - El texto de entrada enmascara el correo («…que enviamos a ma***@…»). Si se escribió el apodo, dice «…al correo de» y el apodo (propuesta P-17 B).
  - Pedir otro código antes de tiempo dice cuántos segundos faltan (CU-02 FA-13).
  - Con el código correcto vuelve al inicio de sesión con el identificador puesto y «Tu cuenta está activa» (CU-02 POST-07).
- descartado por ahora: que la falla de cuenta pendiente traiga el correo enmascarado desde el servidor (propuesta P-17 A); está en T-30j.
- dónde vive: PR Arclyne/bastion#44 (`EmailVerificationView`, `EmailVerificationViewModel`, `LoginViewModel`).
