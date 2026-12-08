---
tipo: decision
id: D-204a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-204a · Las conversiones de canal WCF y de BasicEffect se quedan
- sobre: E-50; grupos High «Suspicious type conversion or check» (6) y «Possible 'System.InvalidCastException' in 'foreach' loop» (3) del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-03): se quedan las 9.
  - `(ICommunicationObject)channel` en `NotificationClient` y `NotificationChannelRegistry`: el proxy lo crea WCF al correr (`CreateChannel`, `GetCallbackChannel`) y siempre implementa `ICommunicationObject`; es la conversión que muestra la documentación de WCF.
  - `foreach (BasicEffect effect in mesh.Effects)` en `SceneModel`: los modelos se compilan con `ModelProcessor`, que pone `BasicEffect`; si cambia, el juego truena al cargar la partida, no a media jugada.
- descartado: guardas `is not` con excepción antes de cada conversión.
- pendiente: entran a la línea base de Qodana Cloud al terminar la auditoría (D-199a).
- dónde vive: sin cambio de código.
