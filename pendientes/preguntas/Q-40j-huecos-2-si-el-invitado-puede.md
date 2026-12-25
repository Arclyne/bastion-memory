---
tipo: pregunta
id: Q-40j
fecha: 2026-12-25
autor: jose
estado: abierta
grupo: proyecto
---
# Q-40j · Huecos 2: si el invitado puede crear salas
Qué hay que decidir: el invitado no puede crear salas ni buscar clasificatorias, y su menú esconde esas opciones sin decir por qué. Con eso, dos invitados no pueden jugar entre sí sin un registrado que cree la sala. CU-10 (actor «Jugador o Invitado, como anfitrión»), CU-12 y CU-03 RN-05 dicen que el invitado crea salas; D-131j y D-136j lo acotaron a propósito. ¿Qué se hace?
- A. Mantener D-131j y D-136j: corregir CU-03, CU-10 y CU-12, y mostrarle al invitado las opciones que piden cuenta con un texto que lo diga (por ejemplo, «Crea una cuenta para crear salas y jugar clasificatorias»).
- B. Dejar que el invitado cree salas (quitar la revisión de cuenta registrada al crear) y seguir sin clasificatorias; los casos de uso quedan como están.

Recomendación de Claude (sin aprobar): A, porque respeta lo que José ya decidió y solo falta decirlo; B si el equipo quiere que dos invitados puedan jugar solos.

Qué se sabe (segunda revisión de huecos, caso 17, confirmado por Fable leyendo main 42f324ec): `MainMenuView.cs:370-382, 512-560`; `PrivateRoomService.cs:39`; `RoomPlayerVerifier.cs:47-54`. El invitado que hereda una sala sí puede administrarla (D-153a), así que D-131j («nunca es anfitrión») quedó vieja.

Bloquea: T-214j.
