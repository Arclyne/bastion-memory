---
tipo: decision
id: D-267j
fecha: 2026-12-08
autor: jose
estado: vigente
tema: estandar
reglas: E-83
---
# D-267j · Los singletons y servicios en segundo plano siguen con IServiceScopeFactory
- sobre: 10.3.1, [[D-060j-r-46-la-excepcion-de-la|D-060j]], [[D-253a-los-services-del-host-reciben-los|D-253a]], T-88a
- Claude eligió (sin aprobar), como pide T-88a revisar aparte: se quedan como están las cuatro clases del Host que no son services WCF y abren un ámbito por operación.
  - `FriendPresenceReporter` (singleton): lo llama `NotificationChannelRegistry` al registrar un canal y cuando un canal se cierra o falla, fuera de cualquier llamada.
  - `MatchClockBackgroundService` y `MatchClosureRetryBackgroundService`: `BackgroundService` con `PeriodicTimer`.
  - `MatchConnectionWatcher` (`IHostedService`): al arrancar recupera las partidas y después atiende el evento `PlayerDisconnected`.
  - Los demás servicios en segundo plano (`MatchmakingBackgroundService`, `RoomCleanupService`, `RoomInvitationExpiryService`) no usan servicios con ámbito y no cambian.
- porqué:
  - [Use scoped services within a BackgroundService](https://learn.microsoft.com/en-us/dotnet/core/extensions/scoped-service), «Rewrite the Worker class»: el servicio en segundo plano recibe `IServiceScopeFactory` y crea un ámbito en cada vuelta. El ejemplo usa `CreateAsyncScope` porque su trabajo es asíncrono; aquí los puertos son síncronos y se queda `CreateScope`.
  - [Dependency injection guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines), «Captive dependency»: un servicio de vida larga no debe retener uno de vida corta. Un singleton que recibiera el puerto por constructor lo retendría, con su `DbContext`, mientras viva el servidor.
  - Ningún framework les abre un ámbito: CoreWCF solo lo hace para la instancia del servicio WCF (D-265j).
- reemplaza a D-060j: su contenido sigue (el envoltorio `LogPresenceFailures` y un `…InOwnScope` por operación), pero ya no como extensión de la excepción de la frontera de red, que desaparece (D-268j).
- dónde vive: `src/Bastion.Server.Host/Friends/FriendPresenceReporter.cs` y `Matches/` (sin cambios).
