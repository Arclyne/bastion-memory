---
tipo: decision
id: D-221a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-221a · Los métodos de interfaz que solo usa la clase concreta se quedan
- sobre: grupo Moderate «Member can be removed from interface» (3) del análisis completo de Qodana (main 1ada119); `ILanguageService.LoadInitialLanguage`, `IMatchmakingPool.FindSearchStart` e `IsAwaitingPresence`
- Angel decidió (2026-12-04): los tres se quedan en su interfaz y entran a la línea base.
- porqué: sacarlos obliga a revisar fakes y llamadores y no gana claridad.
- descartado: sacarlos de la interfaz.
- dónde vive: sin cambio de código.
