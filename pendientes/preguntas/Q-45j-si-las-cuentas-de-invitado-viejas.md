---
tipo: pregunta
id: Q-45j
fecha: 2026-12-30
autor: jose
estado: abierta
grupo: proyecto
---
# Q-45j · Si las cuentas de invitado viejas se marcan como caducadas
Qué hay que decidir (con Angel, porque toca CU-03): el caso de uso pide marcar como caducada una cuenta de invitado sin actividad y hoy ninguna se marca.
- A. Dejarlas así y corregir el caso de uso: al cerrarse la sesión ya nadie puede usar esa cuenta, así que marcarla solo ordena la tabla.
- B. Un estado nuevo, «caducada», al salir y en la revisión que cierra las sesiones vencidas. Pide un script.

Recomendación de Claude (sin aprobar): A.

Qué se sabe: lote 8 de `bastion2.0/context/revision-invitado/02-propuesta.md`.

Bloquea: [[T-49j-caducar-las-cuentas-de-invitado-sin|T-49j]].
