---
tipo: decision
id: D-175a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-175a · Un campo de varias líneas lleva líneas en blanco alrededor
- sobre: 3.2.1, E-36, 6.2
- Angel decidió (2026-12-04): se adopta el estilo de ReSharper. Un campo que ocupa más de una línea lleva una línea en blanco antes y después; los campos de una sola línea del mismo grupo van juntos.
- porqué: Qodana marcó 31 avisos «blank lines are missing» en el PR #69. La 3.2.1 solo hablaba de métodos y propiedades. Angel considera que se lee mejor: el campo largo se ve como un bloque y se distingue dónde termina.
- descartado: configurar ReSharper con 0 líneas alrededor de campos (la recomendación de Claude, para que la línea en blanco solo separe los grupos de la 6.2); juntar en una línea los campos partidos.
- Claude eligió (sin aprobar): `.editorconfig` declara los dos valores de ReSharper (`resharper_blank_lines_around_field = 1`, `resharper_blank_lines_around_single_line_field = 0`) aunque sean los de fábrica, para que la regla quede escrita. Se agregaron 78 líneas en blanco en 41 archivos con un script (solo inserta líneas vacías, no cambia nada más). La 3.2.1 y E-36 llevan la frase nueva y un ejemplo de campos.
- código: compila con 0 avisos y pasan las 2,317 pruebas. La compilación no revisa esta regla (es de ReSharper); la confirma Qodana o Rider.
- pendiente: el LaTeX y el PDF del estándar no tienen la frase nueva de la 3.2.1.
- dónde vive: rama `qodana-review-fixes`, PR #70.
