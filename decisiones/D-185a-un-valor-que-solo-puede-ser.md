---
tipo: decision
id: D-185a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-185a · Un valor que solo puede ser nulo se comprueba con is not null
- sobre: 4.7.1, E-50, D-182a
- Angel decidió (2026-12-04): cuando el valor ya es del tipo y solo puede ser nulo (`LinkDefect?`, `Wall?`), se comprueba con `is not null` y, si es un tipo de valor, se lee con `.Value`. No se usa `is Tipo nombre` ni `is { } nombre`. La 4.7.1 y la E-50 lo dicen. Además, `ListOpenNeighbors` de `WallPolicy` (hoy privado en `PathPolicy`) pasa a LINQ (`Where` + `Select` y `[..]` aparte, 5.3.1).
- porqué: Qodana marcó en el PR #71 un warning «Use null check pattern instead of a type check succeeding on any not-null value» en `ProfileEditViewModel` (venía de D-182a) y una nota «Loop can be converted into LINQ-expression» en `WallPolicy`. `is LinkDefect x` sobre un `LinkDefect?` parece una comprobación de tipo, pero solo descarta el nulo. Con LINQ el ciclo se lee como «los pasos abiertos convertidos en casillas», y en un tablero de 9×9 el costo son microsegundos.
- descartado: `is { } nombre` (corrección rápida de ReSharper), porque es menos claro.
- Claude eligió (sin aprobar): una búsqueda en todo el código encontró 5 casos más (`BoardScene` 2, `MatchTranslator` 2, `ButtonSkin` 1) y se cambiaron también. En `BoardScene` se lee la propiedad otra vez, sin variable nueva.
- pendiente: 3 ciclos más que Qodana propone pasar a LINQ (`PawnMovePolicy`, `MatchmakingPool`, `RoomRegistry`), más uno parcial en `LoginTranslator`.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: rama `qodana-review-fixes`, commits 0b12c33 y 101cd03, PR #71.
