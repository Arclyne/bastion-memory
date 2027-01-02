---
tipo: decision
id: D-362j
fecha: 2026-12-31
autor: jose
estado: vigente
tema: seguridad
---
# D-362j · Bloquearse con códigos en Ajustes también cierra las sesiones
- Jose aprobó (2026-12-31, «apruebo la decisión de código equivocados, se debe de cerrar sesión»): si los códigos equivocados escritos en Ajustes bloquean la cuenta, el servidor cierra todas sus sesiones, igual que con la contraseña. Vale con la aplicación y con el correo.
- al iniciar sesión no se cierra nada: quien supiera la contraseña podría sacar al dueño.
- Claude aplicó la misma regla al activar la verificación, para no tener dos. Ahí casi no pasa: acertar la contraseña borra los errores ([[D-358j-el-cambio-de-contrasena-se-guarda|D-358j]]).
- descartado: dejarlo igual, y cerrar solo la sesión que falló.
- cumple CU-05 y CU-06 FA-04. Antes esos códigos no cerraban sesiones, a propósito.
- dónde vive: PR Arclyne/bastion#128, fusionado el 2027-01-02. Detalle en `bastion2.0/context/revision-general/01-revision-de-todo.md`.
