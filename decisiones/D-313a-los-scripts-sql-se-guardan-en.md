---
tipo: decision
id: D-313a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: construir
---
# D-313a · Los scripts SQL se guardan en UTF-8 sin BOM
- Angel decidió (2026-12-10): «haz todos los arreglos» de la prueba completa ([[T-107a-quitar-el-bom-de-los-scripts|T-107a]]): 01, 02 y 03 se guardan en UTF-8 sin BOM, como pide `.editorconfig` (los otros 18 ya estaban así). La plantilla de D-141a por stdin sigue igual.
- porqué: sqlcmd de mssql-tools18 leyendo de stdin toma el BOM como texto («Incorrect syntax near ''», Msg 102) y aun así `docker exec` sale con 0, así que la base no se creaba sin que se notara. Comprobado en la nube con un script de una línea: con BOM falla, sin BOM pasa.
- Claude eligió (sin aprobar): nada aparte.
- descartado: cambiar la plantilla a `docker cp` y `-i`.
- dónde vive: rama `fix/full-playtest-findings` (encima de main 85211ed), commit 9361545, PR Arclyne/bastion#109 fusionado a main el 2026-12-10 (225cbcd); compila y pasan las 1,892 pruebas de Client.Tests; revisado en el juego en la nube; falta probar en el Mac la plantilla de stdin desde cero..
