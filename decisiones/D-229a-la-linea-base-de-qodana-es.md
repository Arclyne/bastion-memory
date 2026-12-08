---
tipo: decision
id: D-229a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-229a · La línea base de Qodana es el análisis de main después de la auditoría
- sobre: D-195a, D-199a; cierra la auditoría completa de Qodana (main 1ada119, 886 hallazgos)
- Angel decidió (2026-12-04): la línea base es `qodana.sarif.json` en la raíz del repo, el análisis de `main` en 6f92958 (después de los PR #74 y #76) sin cambios: 397 hallazgos, todos revisados y aceptados en las decisiones D-196a a D-228a. El flujo de Qodana corre con `args: --baseline qodana.sarif.json`, así que cada PR y cada push solo marcan lo que no esté en ese archivo.
- porqué: sin línea base, Qodana Cloud seguía contando como problemas actuales los 397 que se decidió dejar, y un hallazgo nuevo se perdía entre ellos.
- cómo se renueva: se reemplaza `qodana.sarif.json` por el SARIF de un análisis más nuevo de `main`, después de revisar qué entra.
- dónde vive: PR #77 de Arclyne/bastion, rama `qodana-baseline`. Comprobado en el análisis del PR: «UNCHANGED: 397, NEW: 0». El formato con coma está obsoleto en la acción y se cambió al de espacio (commit 702245b). Falta ver en Qodana Cloud, después del merge, los 397 como «baseline problems».
