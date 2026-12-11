---
tipo: decision
id: D-311a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: interfaz
---
# D-311a · El diálogo de reporte cabe en 1280x720
- Angel decidió (2026-12-10): «haz todos los arreglos» de la prueba completa ([[T-105a-hacer-que-el-dialogo-de-reporte|T-105a]]): el diálogo de reporte baja de alto: separación 8 → 6, motivos 50 → 46 y descripción 92 → 64.
- porqué: en 1280×720 se cortaban el borde de arriba y los botones.
- Claude eligió (sin aprobar): recortar alturas en lugar de hacer el diálogo desplazable.
- descartado: un `ScrollViewer` dentro del diálogo.
- dónde vive: rama `fix/full-playtest-findings` (encima de main 85211ed), commit 4f08a3f, PR Arclyne/bastion#109 fusionado a main el 2026-12-10 (225cbcd); compila y pasan las 1,892 pruebas de Client.Tests; revisado en el juego en la nube; captura en inglés a 1280×720 con el diálogo entero..
