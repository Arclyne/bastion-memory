---
tipo: decision
id: D-184a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-184a · La guarda no se junta con el return en un operador condicional
- sobre: 4.2.1, E-43, 4.5.1, 9.4.2, E-76, D-018j, D-028j
- Angel decidió (2026-12-04): la guarda queda como `if` con su `return` o su `throw` y no se junta con el `return` siguiente en un `?:`. `.editorconfig` lleva `resharper_convert_if_statement_to_return_statement_highlighting = none`, con el motivo escrito. Un `if` que solo elige entre una expresión que puede ser nula y su alternativa pasa a `??`. La 4.2.1 y la E-43 lo dicen.
- porqué: Qodana marcó 29 notas «'if-return' statement can be rewritten as 'return' statement» en el PR #69. Hay unas 12 guardas que lanzan y unas 17 elecciones entre dos valores. Juntarlas choca con la 4.2.1 (guardas), con R-04 y R-14 de José (un `return` lleva una variable, un literal o una sola llamada) y con la 4.5.1. Tres de las 29 sí rompían la 9.4.2: `if (participant is null) return string.Empty; return participant.Nickname;`.
- descartado: aplicar la sugerencia en los 29 casos; apagarla sin arreglar los casos de la 9.4.2.
- Claude eligió (sin aprobar): una búsqueda en todo el código encontró el mismo caso de nulo en 5 lugares (los 3 de Qodana, más `MatchEndViewModel` y `MatchAbandonmentViewModel`), y se cambiaron los 5 a `string nickname = participant?.Nickname ?? string.Empty; return nickname;`.
- pendiente: ese método de buscar el apodo está repetido en 5 view models de la partida (E-46). Los traductores usan un centinela `(Enum)(-1)` con `GetValueOrDefault`, que `TryGetValue` quitaría. El LaTeX y el PDF no tienen la frase nueva.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: rama `qodana-style-notes` (sale de `qodana-review-fixes`), commit f2b8dc9, PR #72.
