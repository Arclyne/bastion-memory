---
tipo: decision
id: D-180a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-180a · Cada elemento de una lista de varias líneas termina con coma
- sobre: 3.3.1
- Angel decidió (2026-12-04):
  - En una lista de varias líneas (inicializador, expresión de colección, enum, `switch` como expresión), cada elemento termina con coma, también el último.
  - `.editorconfig` configura ReSharper para exigirla: `resharper_trailing_comma_in_multiline_lists = true` y `resharper_trailing_comma_in_singleline_lists = false`.
- porqué:
  - Qodana marcó 171 notas «Remove trailing comma» en el PR #69. Era el valor de fábrica de ReSharper, sin regla de Microsoft ni de Roslyn detrás.
  - El código ya la usaba en 771 de 773 listas, y los ejemplos del estándar también.
  - Con la coma final, agregar, quitar o reordenar un elemento cambia una sola línea: diffs y merges más limpios. Es la tendencia en otros lenguajes (PEP 8, Prettier 3, Go, rustfmt).
- descartado: quitar la coma final (unos 770 cambios sin ventaja).
- código: se agregó la coma en los enums `SearchStatus` y `SearchEndReason`. La 3.3.1 y su regla en `reglas.md` llevan la frase nueva. Compila con 0 avisos.
- dónde vive: rama `qodana-review-fixes`, PR #70.
