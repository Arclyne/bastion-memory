---
tipo: decision
id: D-190a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-190a · Las direcciones de BoardStep son auto-propiedades estáticas
- sobre: 2.3.2, E-10, 6.2, E-56
- Angel decidió (2026-12-04): `NextRow`, `NextColumn` y `OrthogonalSteps` pasan a `public static T Nombre { get; } = valor;`, como pide la 2.3.2. `PreviousRow` y `PreviousColumn` solo se usaban para armar la lista (Rider: «can be made private»), así que quedan como campos `private static readonly` (2.3.2), antes de las propiedades (6.2). Se quitan las propiedades que solo devolvían un campo.
- porqué: Qodana marcó 4 notas «Convert property into auto-property» en el PR #69. Los campos solo existían para armar el arreglo. Los inicializadores estáticos corren en el orden del archivo, así que `OrthogonalSteps` va después de las cuatro direcciones, y el orden de la 6.2 lo deja así.
- descartado: dejar las cuatro públicas por simetría; propiedades privadas, que contradicen la 2.3.2; convertir solo las 4 y dejar `_orthogonalSteps`, porque por la 6.2 el campo iría antes y el arreglo se armaría con `null`; dejarlo como estaba.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: rama `qodana-remaining-notes`, commit 6926bdf, PR #73.
