---
tipo: decision
id: D-197a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-197a · Record.Exception sin aserción se descarta con _
- sobre: D-195a, E-91; grupo High «Return value of [MustUseReturnValue]-annotated method is not used» del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-03): en una prueba que solo verifica el efecto secundario de una acción que lanza, el resultado de `Record.Exception` se descarta de forma explícita: `_ = Record.Exception(logIn);`. Se aplicó a los 66 casos (18 archivos de `tests/Bastion.Server.Application.Tests`), que eran todos los usos de `Record.Exception` como sentencia.
- porqué: por E-91 cada prueba lleva una sola aserción; la excepción ya la verifica una prueba hermana con `Assert.Throws`, y esta solo deja pasar la excepción. El descarte dice que se ignora a propósito, sin cambiar lo que se prueba; hay precedente con `_ = RunSafely(...)` en el cliente.
- descartado: `Assert.Throws` en estas pruebas (dos aserciones, rompe E-91); excluir la regla en `tests/` (escondería un resultado ignorado por error).
- código: compila con 0 avisos y pasan las 2,317 pruebas (Domain 533, Application 775, Client 1,009).
- dónde vive: PR Arclyne/bastion#74 (rama `qodana-full-high`), abierto el 2026-12-03.
