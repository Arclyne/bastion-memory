---
tipo: decision
id: D-176a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-176a · ReSharper no revisa textos traducibles en este código
- sobre: 1.3.1, E-01, E-45, E-79
- Angel decidió (2026-12-04): `.editorconfig` lleva `resharper_localizable_element_highlighting = none`.
- porqué: Qodana marcó 4 «Element is localizable» en el PR #69: el mensaje de `ArgumentOutOfRangeException` en ramas `default`. ReSharper (modo optimista) solo marca textos pasados a parámetros que sus anotaciones dan por traducibles, y en este código eso solo encuentra mensajes de excepción (100 `throw` así). La 1.3.1 pide esos mensajes en inglés; los lee quien programa en la bitácora y el jugador nunca los ve. Lo que ve el jugador ya pasa por `Strings.resx`.
- descartado: pasar los mensajes a `.resx` (choca con la 1.3.1 y la bitácora saldría en el idioma de cada máquina); quitar el mensaje del `throw` (la forma de tres argumentos es la única que guarda el valor recibido).
- dónde vive: rama `qodana-review-fixes`, PR #70.
