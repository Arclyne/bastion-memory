---
tipo: decision
id: D-172a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: cliente
reglas: E-11, E-46
---
# D-172a · Los canales WCF abren y cierran desde ChannelLifecycle
- sobre: D-161a, D-168a, D-171a, 9.5.1
- Angel decidió (2026-12-03): `ChannelCloser` (un solo método, `CloseOrAbort`) se junta con `ChannelConfiguration` en una clase estática `ChannelLifecycle`: cómo nace un canal WCF (binding, dirección, certificado) y cómo muere (cerrar o abortar). También decidió apagar CA2213 solo en `ServiceChannel.cs` y `SessionChannelFactory.cs` desde `.editorconfig`.
- porqué: Angel notó que una clase con nombre de verbo y un solo método choca con la crítica del profesor de código demasiado fragmentado; abrir y cerrar el canal estaban partidos por verbo. El método sí se queda compartido: lo usan `ServiceChannel` (15 canales), `SessionChannelFactory` y `NotificationClient`, y el patrón Close/Abort tiene trampa (E-46). El nombre cumple E-11 y no choca con `ServerConnection`, que sí es la conexión; «Wcf» sobra porque «channel» ya es el término de WCF. CA2213: probado en `ServiceChannel.Dispose`, solo acepta `((IDisposable)_channelFactory).Dispose()`; no acepta `Close()`, `Abort()` ni el campo pasado a `CloseOrAbort`, aunque se encienda su análisis entre métodos. El `Dispose` de una fábrica WCF llama a `Close`, que lanza si el canal falló; Microsoft recomienda Close/Abort en su lugar.
- descartado: nombres `ChannelConnection` y `WcfConnection` (no es una conexión y se confunden con `ServerConnection`), `ChannelPolicy` (las `*Policy` son reglas del juego), `ChannelSetup` (no cubre el cierre), `WcfChannels` (plural, E-11); copiar la lógica de `CloseOrAbort` en cada `Dispose`; `[SuppressMessage]` (D-082a).
- código: `ChannelConfiguration.cs` pasa a `ChannelLifecycle.cs` con `CloseOrAbort` y `LogAndAbort`; se borra `ChannelCloser.cs`; sección nueva al final de `.editorconfig`. Compila sin errores, quedan 11 avisos (CA2213 7 en pruebas y `Navigator`, CA1001 2, IDE0017 2) y pasan las 2,317 pruebas.
- dónde vive: rama local `qodana-recommended-profile`, sin commit.
