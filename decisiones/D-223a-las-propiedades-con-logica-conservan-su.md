---
tipo: decision
id: D-223a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-223a · Las propiedades con lógica conservan su campo explícito
- sobre: E-56; grupo Moderate «Use 'field' keyword» (2) del análisis completo de Qodana (main 1ada119); `ModalLayer._isOpen` y `MatchPlayerViewModel._departureText`
- Angel decidió (2026-12-04): las dos propiedades conservan su campo explícito y entran a la línea base.
- porqué: así está el resto del código (E-56 pone los campos arriba), y `field` solo aparecería en dos lugares.
- descartado: usar la palabra clave `field` de C# 14.
- dónde vive: sin cambio de código.
