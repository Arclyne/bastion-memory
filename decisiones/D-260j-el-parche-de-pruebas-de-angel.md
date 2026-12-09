---
tipo: decision
id: D-260j
fecha: 2026-12-08
autor: jose
estado: reemplazada por D-261j
tema: estandar
---
# D-260j · El parche de pruebas de Angel entra antes de cambiar las pruebas de Application
- sobre: 12, [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]], [[T-89a-revisar-los-adaptadores-falsos-de-las|T-89a]], T-92j
- Jose decidió (2026-12-08): el parche de Angel de D-250a (`pruebas-criterio.patch`, rama `tests-by-technique`) se aplica antes de cualquier cambio a las pruebas de Application de D-255j a D-258j y de las pruebas de las reglas sin prueba.
- porqué: el parche cambia 60 archivos de `tests/` y junta los grupos de pruebas con el mismo escenario y efecto. En las pruebas de Application de main hay 101 grupos con el mismo método y estado (274 pruebas) y 18 pruebas con más de una aserción. Cambiarlas antes haría chocar los dos cambios.
- dónde vive: el parche no está en la computadora de José ni en GitHub (búsqueda del 2026-12-08); D-250a dice que está en los archivos del proyecto. T-92j se lo pide a Angel.
