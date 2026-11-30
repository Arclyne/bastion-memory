---
tipo: pregunta
id: Q-17a
fecha: 2026-11-29
autor: angel
estado: abierta
grupo: hallazgos
---
# Q-17a · El modelo de datos de los requisitos contradice al CU-07
El capítulo de datos de requisitos-bastion (`bd/tex/fase-posterior/atributos/perfil-y-personalizacion.tex` y `bd/fase_posterior/crear_tablas_fase_posterior.sql`) no coincide con CU-07 y CU-08:
- tiene una tabla `Avatar` para una foto subida y cita un CU-07 FA-01, RN-05 y RN-06 que ya no dicen eso; CU-07 hoy pide uno de 32 iconos (RN-06);
- pone `EnlaceRed` e `id_icono` en la «fase posterior», aunque CU-07 y CU-08 son Must (el precedente es REQ D-25, que movió amigos al núcleo);
- `id_icono` cita DES-03 RN-03, no CU-07 RN-06.

Hay que decidir con José si se corrige el capítulo de datos. No bloquea: el código sigue a CU-07 (D-124a). Lo encontró el asesor de Claude el 2026-11-29.
