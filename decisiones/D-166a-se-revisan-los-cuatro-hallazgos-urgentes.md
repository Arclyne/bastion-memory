---
tipo: decision
id: D-166a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: revision
reglas: E-75
---
# D-166a · Se revisan los cuatro hallazgos urgentes de Qodana
- sobre: D-080a; cierra las cuatro tareas de Qodana del 2026-12-03 (pin de Xml, lock de MatchGate, cast de SceneModel, CallerAddress y DialogCard)
- Angel decidió (2026-12-03): arreglar los hallazgos urgentes de Qodana, juzgando antes si cada uno es un problema real. Cambió:
  - El pin de `System.Security.Cryptography.Xml` en `Directory.Packages.props` ("Security pins") sube de 10.0.12 a 10.0.15. Con el pinning transitivo, Pkcs lo sigue solo a 10.0.15 en Bastion.Client.Networking, Bastion.Client y Bastion.Client.Tests; no hizo falta fijar Pkcs. `dotnet list package --vulnerable --include-transitive` ya no marca ningún proyecto.
  - `CallerAddress.ReadRemoteAddress` cambia el cast directo por `property is not RemoteEndpointMessageProperty remoteEndpoint`, que cae en `UnknownAddress` igual que cuando falta la propiedad. El `TryGetValue` con `bool` de D-080a se queda.
- porqué: los paquetes 10.0.12 tenían avisos altos de seguridad y el servidor ya resolvía Pkcs 10.0.13. `CallerAddress` solo sirve para registrar la dirección, así que un valor raro debe caer en la dirección desconocida y no tumbar la operación.
- Claude eligió (sin aprobar): no cambiar tres avisos porque no son fallas reales.
  - `MatchGate.HasPendingClosure`: `_closureStore` es `readonly` y `MatchClosureStore` protege cada lectura con su propio lock. El lock por partida no cerraría la carrera entre la consulta y `Run`, y `Run` vuelve a revisar dentro del lock y lanza `MatchClosurePendingException`, que las interfaces ya documentan.
  - `SceneModel` con `foreach (BasicEffect ...)`: los tres modelos de `Content.mgcb` pasan por `ModelProcessor` sin `DefaultEffect`, que siempre da `BasicEffect`.
  - `DialogCard`: lo virtual en el constructor es `AddChild` de Gum (`Width`, `Height` y `Visual` no lo son) y ninguna de las 16 tarjetas lo sobrescribe.
- descartado: `OfType<BasicEffect>()` en `SceneModel` (dibujaría mal sin avisar en vez de fallar); tomar el lock por partida en `HasPendingClosure` (no cierra ninguna carrera).
- dónde vive: PR Arclyne/bastion#67 (rama `claude/project-thread-5iq1cb`, commit 2a1a8af sobre main 5c4e510), sin fusionar. Compila sin errores ni advertencias (ya sin los avisos NuGet de Pkcs/Xml) y pasan las 2,313 pruebas (533 de dominio, 775 de servidor y 1,005 de cliente). No se abrió el juego ni se volvió a correr Qodana.
