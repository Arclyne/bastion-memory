---
tipo: decision
id: D-275j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: estandar
reglas: E-89, E-90, E-91
---
# D-275j · Cada lote de pruebas decide qué sobra y qué falta con una combinación de técnicas
- sobre: [[T-94j-rehacer-el-plan-de-pruebas-de|T-94j]], [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]], [[D-254a-cada-capa-se-prueba-aislada-con|D-254a]].
- José decidió (2026-12-09, «Sí, agrégala»): cada lote del plan de pruebas rehecho usa la misma combinación para decidir qué prueba sobra y cuál falta.
  - Al diseñar: un caso base por tipo de efecto (el camino normal, que sirve de valor válido de cada partición y de fila «todo pasa»); un caso por cada entrada inválida, nunca dos juntas; MC/DC en condiciones compuestas (N + 1 casos); valores límite solo donde el código compara; lo que solo cambia el dato va en `[Theory]`.
  - Al reducir: se mide qué líneas y ramas recorre cada método de prueba (cada uno corrido solo con cobertura); se elige el conjunto más chico que conserva cada línea y rama, una prueba por método y resultado esperado, y las pruebas que la cobertura no distingue (argumentos nulos, límites, particiones que pasan por la misma línea); lo que queda del mismo escenario y efecto se junta en una tupla; se confirma con cambios a propósito antes y después.
- porqué: José pidió una combinación de técnicas que bajara más el número de pruebas sin perder estructura ni cobertura. En una muestra de 8 clases de todas las capas (327 casos), la combinación dejó 263 (−20 %), contra 301 (−8 %) con solo juntar en tuplas, con la misma cobertura de líneas y ramas. Con solo la cobertura bastaban 124, pero se perdían la prueba de que un apodo válido devuelve `true`, un límite exacto y las de argumentos nulos.
- fuentes:
  - Harrold, Gupta y Soffa (1993), ACM TOSEM 2(3), 270–285, el algoritmo de reducción con la misma cobertura: <https://www.doi.org/10.1145/152388.152391>
  - Rothermel, Harrold, Ostrin y Hong (1998), ICSM, 34–43, reducir solo por cobertura puede bajar la detección: <https://bibtex.github.io/ICSM-1998-RothermelHOH.html>
  - Jeffrey y Gupta (2007), IEEE TSE 33(2), 108–123, conservar lo que otro criterio necesita: <https://researchr.org/publication/JeffreyG07/bibtex>
  - Shi, Gyori, Gligoric, Zaytsev y Marinov (2014), FSE, 246–256, reducir cuidando los mutantes: <https://mir.cs.illinois.edu/gyori/pubs/fse14reduction.pdf>
  - Myers, *The Art of Software Testing*, capítulo 4, un caso por clase inválida: <https://www.cs.purdue.edu/homes/bxd/307/MyersChap04.html>
  - Ammann y Offutt, criterios de partición de entradas: <https://cs.gmu.edu/~johnsonb/fall23/lectures/Lecture_17_ISP(6.2).pdf>
- Claude eligió (sin aprobar): las pruebas protegidas se reconocen por su nombre (`Null`, `Exactly`, `Other`…) y se confirman con los cambios a propósito; un lote 15 nuevo aplicaría el criterio a las pruebas del Host y de los clientes de red (lotes 1 a 8), y espera el permiso de José; la base de datos y el flujo de GitHub pasan a ser los lotes 16 y 17.
- se deja igual: una prueba por tipo de efecto y la tupla para un mismo efecto (D-250a); objetos falsos escritos a mano por puerto (D-254a); una fila por valor de enumeración, ahora una sola vez por traductor.
- descartado: reducir solo por cobertura (pierde resultados, límites y guardas); juntar varios valores válidos en una prueba (si falla no se sabe cuál la rompió); MC/DC con enmascaramiento (las guardas de Bastión son condiciones independientes).
- pendiente: D-254a pide citar solo Microsoft Learn, xUnit y CoreWCF; estas técnicas vienen de libros y artículos, hay que avisarle a Angel.
- dónde vive: [[plan-pruebas-rehecho]], sección 3 (copia de trabajo en `bastion2.0/context/revision-pruebas/`); la medición en el scratchpad de la sesión (`plan-rehecho/cobertura_por_prueba.py`, `combinada.py`). Sin cambios en el repositorio.
