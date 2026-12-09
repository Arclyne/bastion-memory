---
tipo: decision
id: D-261j
fecha: 2026-12-08
autor: jose
estado: vigente
tema: estandar
---
# D-261j · Los cambios de T-89a se hacen sin esperar el parche de Angel
- sobre: 12, [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]], [[T-89a-revisar-los-adaptadores-falsos-de-las|T-89a]], T-92j
- Jose decidió (2026-12-08): implementar ya D-255j, D-257j y las pruebas de las reglas sin prueba, sin esperar el parche de Angel de D-250a, que no está en esta computadora ni en GitHub. Reemplaza el orden de D-260j.
- porqué: el parche no se puede conseguir hoy y T-89a es la primera tarea del orden de Angel.
- consecuencia: cuando llegue el parche (T-92j) puede chocar con las pruebas de Application que cambian aquí; se integra a mano en ese momento.
- Claude eligió (sin aprobar): hacerlo en una rama nueva desde main, `review-application-fakes`, sin commit. D-256j no entra todavía: José la aceptó con la condición de preguntar antes a Angel (Q-23j).
- dónde vive: commit en la rama local `review-application-fakes`, sin subir.
