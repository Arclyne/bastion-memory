---
tipo: decision
id: D-157a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: interfaz
---
# D-157a · FA-02 de CU-09 queda cubierto por la hoja de D-148a
- Angel decidió (2026-11-30): FA-02 de CU-09 (hoja rápida) queda cubierto por la hoja de [[D-148a-la-busqueda-clasificatoria-elige-modo-y|D-148a]]: «Buscar partida» ya abre una hoja sobre el menú con el modo y el reloj de la última búsqueda preseleccionados (`SearchChoiceSheetView`, `SearchChoiceStore`). Se quita del texto de FA-02 el enlace a la pantalla completa, porque esa pantalla no existe.
- porqué: D-148a descartó la pantalla completa de modos; la única pieza de FA-02 sin construir era un enlace a ella.
- Claude eligió (sin aprobar): en `requisitos-bastion/casos/CU-09-buscar-partida.tex`, FA-02 pasa a describir la hoja con la última elección preseleccionada, sin el enlace; el paso 1 del FN no se toca.
- descartado: construir una pantalla completa de modos solo para cumplir el enlace (ya descartada en D-148a).
- dónde vive: código sin cambios (main f7aa741). Cambio de texto en requisitos-bastion sin commit.
