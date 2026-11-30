---
tipo: decision
id: D-152a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: reglas
---
# D-152a · Para el strike cuentan todos los reportes pendientes
- Angel decidió (2026-11-30, en la prueba en vivo): para el strike cuentan todos los reportes `PENDING` contra el jugador, sin importar su antigüedad ni de qué partida o sala vienen. No se filtra por fecha.
- porqué: en la prueba el strike 1 saltó con dos reportes nuevos porque contó uno `PENDING` de agosto de otra partida; Angel decidió que así se queda.
- descartado: una ventana de tiempo para el conteo.
- dónde vive: `PlayerReportService` y `ReportPolicy.StrikeReporterCount` (D-142a); main 3ca5ddd.
