---
tipo: decision
id: D-179a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-179a · Una lambda pasada como argumento va en variable de delegado, no en función local
- sobre: 5.1.1, E-51, D-018j, D-028j
- Angel decidió (2026-12-04): se mantiene el patrón `Func<…> x = () => …;` y se pasa la variable. No se usan funciones locales. `.editorconfig` lleva `resharper_convert_to_local_function_highlighting = none`, y la 5.1.1 y la E-51 lo dicen.
- porqué: Qodana marcó 233 notas «Convert delegate variable into local function» en el PR #69. El patrón viene de la regla de José de que un `return` lleve solo argumentos simples. De 643 variables, 639 se pasan como argumento: el delegado se crea igual y no hay ganancia de rendimiento. Las 4 que se invocan ahí mismo vienen de un diccionario o de un método, no de una lambda. Ninguna usa recursión, genéricos ni `yield`. Con función local el método se lee de abajo hacia arriba y suma un método dentro de otro (la fragmentación que criticó el profesor).
- descartado: funciones locales en los 643 casos; mixto (en la práctica no tenía casos).
- dónde vive: rama `qodana-review-fixes`, PR #70.
