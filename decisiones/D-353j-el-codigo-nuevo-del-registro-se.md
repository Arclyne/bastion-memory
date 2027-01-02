---
tipo: decision
id: D-353j
fecha: 2026-12-30
autor: jose
estado: vigente
tema: reglas
---
# D-353j · El código nuevo del registro se guarda solo si el correo salió
- Jose decidió (2026-12-30, opción A de la decisión 1 de crear cuenta):
  - al reenviar, el servidor manda primero el correo y cambia el código solo si el correo se aceptó; si falla, el anterior sigue sirviendo;
  - el correo y la pantalla dicen que solo sirve el último código;
  - si falla la conexión con el correo, el servidor espera un segundo y conecta otra vez, dentro de los mismos diez segundos. Solo repite la conexión, nunca el mensaje.
- porqué: un reenvío fallido dejaba al jugador sin ningún código que sirviera.
- contradice CU-02 FA-13, que cambia el código antes de enviarlo. Falta avisar a Angel y corregir el documento.
- descartado: una biblioteca de reintentos y una bandeja de salida en la base.
- dónde vive: PR Arclyne/bastion#123, fusionado el 2027-01-02. Detalle en `bastion2.0/context/revision-crear-cuenta/05-lote-3-codigo.md` y `09-lote-7-codigo.md`.
