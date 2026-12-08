---
tipo: decision
id: D-183a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-183a · El tipo se escribe en new cuando la instrucción no lo muestra
- sobre: 3.4.1, E-38, D-178a
- Angel decidió (2026-12-04): `new(...)` solo cuando el tipo está escrito a la izquierda en la misma instrucción. Al asignar una propiedad declarada en otra parte o en un `return`, se escribe `new Tipo(...)`. La 3.4.1 y la E-38 lo dicen, con un ejemplo de `return`.
- porqué: Qodana marcó 10 notas «Use preferred style of 'new' expression when created type is not evident» en el PR #70. Venían de elementos de colección que el script de D-178a cambió en `ModeTiles = [...]`, `Reasons = [...]` y `return [...]`: quien lee la línea no ve qué se construye. El código ya escribía `return new MatchFormat(...)` con el tipo.
- descartado: pedir `new()` siempre (`resharper_object_creation_when_type_not_evident = target_typed`), porque lo extendería a todo `return` y argumento y contradice «solo cuando el tipo es evidente»; apagar la nota.
- Claude eligió (sin aprobar): no se toca `.editorconfig`, porque el valor por defecto de ReSharper ya pide el tipo. Se revisaron los demás elementos de colección y ninguno más cae en este caso.
- pendiente: el LaTeX y el PDF no tienen la frase nueva.
- código: `PlayerCardViewModel` (3), `ReportDialogViewModel` (5) y `TestMatchCloser` (2). Compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: rama `qodana-review-fixes`, commit 02052c7, PR #71.
