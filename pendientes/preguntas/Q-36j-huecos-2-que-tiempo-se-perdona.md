---
tipo: pregunta
id: Q-36j
fecha: 2026-12-25
autor: jose
estado: abierta
grupo: proyecto
---
# Q-36j · Huecos 2: qué tiempo se perdona y desde cuándo cuentan los 60 s tras un reinicio
Qué hay que decidir:
1. Al recuperar las partidas tras un reinicio, ¿se perdona solo el tiempo en que el servidor estuvo apagado (lo que dicen CU-19 RN-05 y FA-07) o todo lo gastado del turno en curso (lo que hace el código)?
2. ¿Los 60 s de ausencia empiezan de nuevo para todos en el arranque (D-095a, lo que hace el código) o se conserva desde cuándo estaba fuera cada jugador (la Observación de CU-19)?

Qué se sabe (segunda revisión de huecos, caso 04, confirmado por Fable leyendo main 42f324ec): `Bastion.Domain/Matches/Match.cs:226-234` pone el arranque como inicio del turno y como hora de desconexión de todos. En D-093a, Angel aprobó que el turno empiece en el arranque; perdonar el tiempo previo quedó como «Claude eligió (sin aprobar)» y «José no lo ha visto». Efecto: un reloj vencido y aún sin cerrar revive, y quien llevaba 50 s fuera recibe 60 s nuevos. Es muy raro y de gravedad baja.

Recomendación de Claude (sin aprobar), añadida al cerrar la segunda revisión: ratificar el código y corregir CU-19 RN-05, FA-07 y su Observación. Que el turno empiece en el arranque ya lo aprobó Angel en D-093a, y que los 60 s cuenten desde el arranque, en D-095a; solo «perdonar lo gastado del turno» fue elección de Claude. Es muy raro, la regla simple es fácil de explicar al jugador, y seguir el caso de uso obliga a guardar el tiempo gastado en cada jugada solo para este caso. El salto de la hora del servidor (T-241j) es otro problema y no depende de esto.

Bloquea: la parte del reloj de [[T-178j-huecos-2-casos-menores-del-reinicio|T-178j]]. Si se decide seguir el caso de uso, hay que guardar el tiempo gastado antes de la caída; si se deja el código, hay que corregir CU-19.
