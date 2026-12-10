---
tipo: pregunta
id: Q-25j
fecha: 2026-12-09
autor: jose
estado: abierta
grupo: hallazgos
---
# Q-25j · El registro dice si un correo ya tiene cuenta
- **Para José y Angel.** Al registrarse, «Ese correo ya tiene una cuenta» deja saber qué correos están registrados (OWASP Authentication Cheat Sheet, «Authentication and Error Messages»). Cambiar el texto no basta: el registro se detiene ahí y no pasa a pedir el código. Salió de [[T-98j-decir-menos-en-los-mensajes-del|T-98j]].
- **Opciones** (propuesta de mensajes, sección 4.2, `bastion2.0/context/revision-mensajes/propuesta-mensajes.md`):
  - (a) el registro siempre responde «Te enviamos un código»; si el correo ya tenía cuenta, al correo le llega un aviso en lugar del código. Toca el servidor, el correo, el cliente y CU-02.
  - (b) dejarlo como está.
- lo que se sabe: el nombre de usuario ocupado no tiene este problema, porque los nombres ya se ven en el ranking. El inicio de sesión también deja ver que una cuenta existe cuando está bloqueada, y eso se aceptó en [[D-295j-los-avisos-de-bloqueo-y-suspension|D-295j]].
- Claude recomendó (sin aprobar) dejarlo como pregunta y no meterlo en los lotes de T-98j. José lo dejó para después en [[D-296j-la-propuesta-de-mensajes-del-cliente|D-296j]].
- bloquea: cambiar CU-02, que deciden José y Angel.
