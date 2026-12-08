---
tipo: decision
id: D-218a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-218a · Las consultas SQL interpoladas de EF no se marcan como inyección
- sobre: grupo Moderate «SQL injection» (2) del análisis completo de Qodana (main 1ada119); `AccountRepository` y `DeleteProcedure.Run`
- Angel decidió (2026-12-04): no se cambia nada y los dos entran a la línea base de Qodana Cloud. La regla sigue activa.
- porqué: `Database.SqlQuery` recibe un `FormattableString`, y EF convierte cada `{…}` en un parámetro de SQL, así que no hay texto armado a mano. La regla se deja para atrapar SQL armado con `+` o `string.Format`.
- descartado: agregar una prueba que lo demuestre; apagar la regla.
- dónde vive: sin cambio de código.
