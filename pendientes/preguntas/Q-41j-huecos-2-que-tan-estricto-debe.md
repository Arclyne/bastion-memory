---
tipo: pregunta
id: Q-41j
fecha: 2026-12-25
autor: jose
estado: abierta
grupo: proyecto
---
# Q-41j · Huecos 2: qué tan estricto debe ser el filtro de palabras
Qué hay que decidir: el filtro solo detecta la palabra completa, así que pasan variantes como «SoyTonto», «Admin1», «t0nt0» o «t o n t o», también en el apodo, que no se puede cambiar. Ningún caso de uso ni decisión fija el alcance. ¿Qué se hace?
- A. Seguir con la palabra completa, pero normalizar antes: quitar espacios y signos entre letras, cambiar números que parecen letras (0→o, 1→i, 3→e, 4→a) y aceptar plurales. Pocos falsos positivos.
- B. Además, en el apodo, buscar el término dentro de otras palabras («SoyTonto»). Más estricto, pero puede rechazar apodos inocentes que contengan un término corto.
- C. Dejarlo como está y solo ampliar la lista de términos.

Recomendación de Claude (sin aprobar): A en los chats y B en el apodo, porque el apodo es permanente y público, y un apodo rechazado solo obliga a elegir otro.

Qué se sabe (segunda revisión de huecos, caso 36, confirmado por Fable leyendo main 42f324ec): `Bastion.Domain/Chat/ChatWordFilter.cs:18-22`; la lista son 8 términos de prueba (`bastion/database/03_insert_test_data.sql:57-65`); los enlaces del perfil no pasan por el filtro.

Bloquea: T-239j.

Respondida en parte (José, 2026-12-30): el apodo usa la forma estricta de [[D-354j-el-filtro-de-apodos-reconoce-la|D-354j]]. Sigue abierto el chat.
