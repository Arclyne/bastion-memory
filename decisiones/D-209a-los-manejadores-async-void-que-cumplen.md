---
tipo: decision
id: D-209a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-209a · Los manejadores async void que cumplen E-80 se quedan
- sobre: E-80, D-199a, D-206a; grupo Moderate «Avoid using 'async' for methods and functions with the 'void' return type» del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-03): los 50 `async void` del cliente se quedan como están y la regla sigue activa; entran a la línea base de Qodana Cloud cuando se fije. Cada manejador nuevo vuelve a aparecer para revisar que tenga su `try`.
- porqué: los 50 son manejadores de eventos (`Click` de Gum pide `void`) y cumplen E-80: el cuerpo está dentro de un `try` (uno tiene antes una guarda `if (!IsOpen) return;` que no falla), el view model atrapa las fallas de red y la vista atrapa `ObjectDisposedException`.
- descartado: excluir la regla en `qodana.yaml` (dejaría de marcar un manejador nuevo sin `try`); métodos `void` que lanzan la tarea sin esperarla (va contra E-80 y pierde las excepciones).
- dónde vive: sin cambio de código.
