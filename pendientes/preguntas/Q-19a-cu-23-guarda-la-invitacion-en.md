---
tipo: pregunta
id: Q-19a
fecha: 2026-11-30
autor: angel
estado: abierta
grupo: hallazgos
---
# Q-19a · CU-23 guarda la invitación en la base o solo en memoria
El código de CU-23 guarda los retos solo en memoria (D-128a), como las plazas y los expulsados (REQ D-24). Pero el comentario del procedimiento de bloqueo en `database/02_create_tables.sql` habla de borrar «invitations» del par, y el resumen de los requisitos que Claude recuerda dice que la invitación se guarda; nadie lo comprobó contra `requisitos-bastion/casos/CU-23-invitar-amigo-a-jugar.tex` ni contra el modelo de la fase posterior (REQ D-22).

Hay que decidir si el núcleo necesita una tabla de invitaciones o si queda en memoria. No bloquea probar el caso. Lo encontró Claude el 2026-11-30.
