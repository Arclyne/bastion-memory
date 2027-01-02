---
tipo: tarea
id: T-286j
fecha: 2027-01-02
autor: jose
estado: pendiente
grupo: estandar
---
# T-286j · Corregir las 137 faltas al estándar que están solo en las pruebas
- hecho cuando: cada falta de `tests/` en [[faltas-al-estandar]] está corregida o tiene una decisión que la justifica, y su renglón se borró de la nota.
- las que más se repiten son lambdas que cambian una variable de fuera (5.1.2), manejadores sin `Handle` (2.12.2) y clases de prueba con el nombre de un tema (12.1.1).
- cómo: por lotes, del 9 al 11, de la [[T-301j-estandar-lote-9-nombres-y-forma|T-301j]] a la [[T-303j-estandar-lote-11-una-comprobacion-por|T-303j]].
- bloqueada por: [[Q-48j-que-reglas-del-estandar-alcanzan-a|Q-48j]], en lo que toca a las clases por tema. Lo demás puede avanzar.
