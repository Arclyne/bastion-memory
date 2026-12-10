---
tipo: decision
id: D-277j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: estandar
---
# D-277j · Las vistas de Gum no llevan pruebas unitarias
- reemplaza a: [[D-276j-las-pantallas-no-llevan-pruebas-nuevas|D-276j]], que leyó «pantallas» como los modelos de vista.
- sobre: el plan [[T-94j-rehacer-el-plan-de-pruebas-de|T-94j]] y la propuesta [[T-95j-juntar-el-manejo-de-fallas-repetido|T-95j]].
- José decidió (2026-12-09, «no es necesario realizar pruebas de pantallas», y al preguntarle a qué se refería, «Vistas de Gum»): las vistas de Gum (las 40 clases `…View` que dibujan cada pantalla) no llevan pruebas unitarias; se prueban abriendo el juego.
- porqué: necesitan la tarjeta gráfica para crearse; el plan ya las dejaba fuera por eso.
- se deja igual: los modelos de vista (`…ViewModel`, 864 casos hoy) sí llevan pruebas. Siguen los lotes 13 y 14 del plan, la parte de chat del lote 12 y la parte C de T-95j; las cifras vuelven a unos 3,620 casos y 2,800 métodos.
- descartado: la lectura de D-276j (quitar los lotes 13 y 14).
- dónde vive: [[plan-pruebas-rehecho]] (secciones 1 y 2) y [[propuesta-abstracciones]] (al inicio).
