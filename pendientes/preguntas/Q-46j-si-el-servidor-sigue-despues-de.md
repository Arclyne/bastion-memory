---
tipo: pregunta
id: Q-46j
fecha: 2027-01-01
autor: jose
estado: abierta
grupo: proyecto
---
# Q-46j · Si el servidor sigue después de un error que nadie previó
Qué hay que decidir (con Angel, porque toca los servicios de fondo y roza el estándar): Jose aprobó que una revisión que falla por algo no previsto se anote en la bitácora y que la siguiente corra igual. Falta el visto bueno de Angel.
- A. Anotar y seguir (aprobada por Jose y ya en el PR Arclyne/bastion#129, cuya descripción se lo pregunta a Angel).
- B. `BackgroundServiceExceptionBehavior.Ignore`: una línea, pero el servicio que falló queda detenido sin que nada lo avise.
- C. Dejar que el servidor se apague y que otro programa lo levante: arranca limpio, pero corta todas las partidas y hoy no hay quien lo levante.

El punto delicado: el estándar v2.8 (9.3.1) no permite atrapar `Exception`. El código no lo hace: espera la tarea con `ConfigureAwaitOptions.SuppressThrowing` y después pregunta `IsFaulted`. El efecto es el mismo que atrapar cualquier error.

Recomendación de Claude: A.

Qué se sabe: lote 7 de `bastion2.0/context/revision-buscar-partida/02-propuesta.md` (decisión 3) y `09-lote-7-codigo.md`.

Bloquea: nada.
