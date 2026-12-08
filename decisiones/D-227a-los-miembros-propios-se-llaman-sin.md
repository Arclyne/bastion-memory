---
tipo: decision
id: D-227a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-227a · Los miembros propios se llaman sin this
- sobre: grupo Low «Add/remove 'this.' qualifier» (9) del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-04): se quitan los 9 `this.` (siete `this.SetBinding` y dos `this.Dock`), como ya se llamaba en otras 13 vistas, y que la compilación lo marque desde ahora.
- porqué: el estándar no dice nada, y .NET por omisión pide no escribirlo; en dos archivos convivían las dos formas en líneas seguidas.
- código: se quitaron los 9 (commit 7343a26, rama `qodana-full-moderate`); compila con 0 avisos y pasan las 2317 pruebas. La parte de la compilación no se pudo: con `dotnet_style_qualification_for_* = false:warning` y `IDE0003` como advertencia, la compilación no marcó ni un `this._campo` de prueba, así que esas líneas no se dejaron. Qodana sigue marcando un `this.` nuevo con su propia regla.
- descartado: dejarlos.
