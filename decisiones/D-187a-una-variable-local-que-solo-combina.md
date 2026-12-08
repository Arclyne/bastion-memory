---
tipo: decision
id: D-187a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-187a · Una variable local que solo combina constantes se declara const
- sobre: 2.3.1, 2.3.2, E-09, E-10
- Angel decidió (2026-12-04): una variable local cuyo valor solo combina constantes y literales se declara `const`, en PascalCase (2.3.1). La 2.3.2 y la E-10 lo dicen, con un ejemplo.
- porqué: Qodana marcó 8 notas «Convert local variable or field into constant» en el PR #69. La E-10 ya pedía `const` para todo valor conocido al compilar, pero el código no tenía ninguna constante local.
- descartado: subirlas a constantes de la clase, porque cada una la usa una sola prueba; apagar la nota, porque contradice la E-10.
- Claude eligió (sin aprobar): un script buscó en todo el código las variables con tipo integrado que solo combinan constantes y literales y que no se reasignan. Encontró 18, entre ellas las 8 de Qodana: 2 en código del juego (`ProfilePhotoPreparer` y `ProfilePhotoViewModel`) y 16 en pruebas. Se descartaron los `bool x = false` que cambian dentro de un manejador.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: rama `qodana-remaining-notes`, commit 36d9add, PR #73.
