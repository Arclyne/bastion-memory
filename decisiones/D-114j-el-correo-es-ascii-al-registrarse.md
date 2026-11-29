---
tipo: decision
id: D-114j
fecha: 2026-11-28
autor: jose
estado: vigente
tema: reglas
---
# D-114j · El correo es ASCII al registrarse y admite Unicode al iniciar sesión
- Jose decidió (2026-11-27, propuesta P-8 del lote 3 del registro en el journal):
  - Para registrarse, el correo sigue una regla ASCII (AccountPolicy.IsValidEmail, en el cuestionario y en el servidor).
  - Para iniciar sesión, el identificador acepta letras Unicode (AccountPolicy.IsValidLoginIdentifier), así nadie que ya tenga cuenta se queda fuera.
- porqué: mandar a un correo con letras fuera de ASCII exige que el servidor de correo tenga SMTPUTF8 (RFC 6531). Con ASCII, toda cuenta nueva se puede contactar con cualquier servidor.
- descartado: ASCII para todo (dejaba fuera de su correo a cuentas como `josé.peña@correo.mx`) y Unicode para todo.
- dónde vive: PR Arclyne/bastion#44 (`AccountPolicy`).
