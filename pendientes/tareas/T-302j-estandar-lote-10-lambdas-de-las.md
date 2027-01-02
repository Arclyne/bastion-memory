---
tipo: tarea
id: T-302j
fecha: 2027-01-02
autor: jose
estado: pendiente
grupo: estandar
---
# T-302j · Estándar, lote 10: lambdas de las pruebas
- qué corrige: lambdas que cambian una variable de fuera: pasan a un método con nombre y un campo.
- cambia: pruebas. Son 29 faltas de la lista.
- reglas de la v2.8: 2.1.4, 2.1.5, 2.2.3, 5.1.1, 5.1.2 y 9.4.3.
- cuidado: el campo nuevo tiene que empezar con un valor distinto del esperado, o la prueba pasaría sin probar nada.
- código: ya está escrito y probado en una copia. En la computadora de José, `bastion2.0/context/revision-estandar/12-lote-10-codigo.md` lo explica y `parches/lote-10.patch` lo aplica.
- hecho cuando: el lote tiene su commit, pasan las pruebas y de [[faltas-al-estandar]] se borraron sus renglones y su fila del plan (lote 10).
- bloqueada por: [[T-301j-estandar-lote-9-nombres-y-forma|T-301j]].
