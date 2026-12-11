---
tipo: decision
id: D-303a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: estandar
---
# D-303a · La partida punta a punta se prueba con SQL Server real
- sobre: [[D-302a-las-pruebas-cierran-primero-los-huecos|D-302a]], [[D-254a-cada-capa-se-prueba-aislada-con|D-254a]]
- Angel decidió (2026-12-10, «continua pero ten en cuenta lo del pr 100»): la fase 8 se adapta a lo que trajo el PR 100 (NSubstitute y SQL Server real con Testcontainers) en vez de usar dobles a mano en Application.
- Claude eligió (sin aprobar): un proyecto aparte, `tests/Bastion.Server.Integration.Tests`, con 3 pruebas en `Matches/TestMatchFlow`: clasificatoria a 2 hasta la meta (elo 1016/984 guardado en la base), privada a 4 desde una sala con una salida (lugares 1, 4, 2, 3) y clasificatoria que termina por reloj (`Timeout`). Arma los servicios con `AddBastionApplication` (Host) y `AddBastionAdapters` sobre SQL Server real; NSubstitute solo en los avisos a los clientes (`IMatchmakingNotifier`, `IMatchMoveNotifier`, `IMatchDrawNotifier`, `IMatchEndNotifier`, `IRoomNotifier`). Reusa `BastionDatabase` y `AccountSampleFactory` de Persistence.Tests como archivos enlazados; `BastionDatabase` gana `CreateAdapterServices()`.
- porqué: la composición real está en Host, así que Application.Tests no puede armarla sin depender de Host; meterlas en Host.Tests obligaría a tener Docker para las pruebas aisladas del Host (D-254a). Enlazar el arranque de la base evita duplicar ~100 líneas que SonarCloud marcaría. Cada prueba falló al romper a propósito el guardado de estadísticas, la búsqueda de relojes vencidos y el guardado de la salida (`SaveDeparture`). La prueba del reloj mostró que el turno empieza tras `MatchClockPolicy.OpeningDelay` (3 s).
- contraseñas de prueba (2026-12-10, PR 106): SonarCloud S2068 marcó las contraseñas literales de `TestPasswordHasher` y `MatchFlowServer`; ahora se generan al azar en cada corrida, como ya hace `BastionDatabase` con la del servidor. No se marcó el aviso como falso positivo.
- descartado: carpeta `Integration` en Application.Tests con dobles con estado (el usuario prefiere NSubstitute y SQL Server real a fakes a mano); carpeta en Host.Tests.
- dónde vive: main (PR 106, fusionado 2026-12-10).
