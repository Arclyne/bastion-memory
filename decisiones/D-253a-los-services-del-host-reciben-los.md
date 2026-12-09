---
tipo: decision
id: D-253a
fecha: 2026-12-08
autor: angel
estado: vigente
tema: estandar
reglas: E-83
---
# D-253a · Los services del Host reciben los puertos por constructor y CoreWCF abre el ámbito por llamada
- sobre: 10.3.1, D-060j, D-246a (descartado: «cambiar la excepción de 10.3.1 por CoreWCF»)
- Angel decidió (2026-12-08): que el ámbito por llamada lo abra el framework. Que cada service WCF del Host cree un `IServiceScope` y pida el puerto con `GetRequiredService` es sobreingeniería y está mal. Los 16 services `PerCall` reciben su puerto de Application (`IPlayedMatchService`, etc.) por constructor y no saben nada de ámbitos ni del `DbContext`. Lo aplica José (T-88a).
- porqué: la excepción de 10.3.1 parte de que «el framework no permite inyectar dependencias con un ámbito por llamada», y en CoreWCF 1.9.1 (la versión de `Directory.Packages.props`) eso no es cierto:
  - Código fuente, tag `v1.9.1`: `ServiceHostObjectModel` pone `DependencyInjectionWithLegacyFallbackInstanceProvider` a todo servicio que no sea `Single`. Si el servicio está registrado en DI, crea un `IServiceScope` por `InstanceContext`, resuelve el servicio de ese ámbito y lo libera en `ReleaseInstance`. Con `PerCall` hay un `InstanceContext` por llamada, o sea un ámbito por llamada.
  - Prueba real (Claude, 2026-12-08, .NET 10, CoreWCF 1.9.1 sobre NetTcp): servicio `PerCall` + `ConcurrencyMode.Multiple` registrado `AddTransient`, con un puerto `AddScoped` por constructor. 6 llamadas en paralelo: 6 puertos distintos, los 6 liberados con `Dispose` al terminar, y el puerto del constructor es el mismo que da el `IServiceProvider` del ámbito de la llamada.
  - Así lo hace ASP.NET con sus controladores; la raíz de composición (`ServiceRegistration`) es quien arma las dependencias, como pide la arquitectura hexagonal.
- Claude eligió (sin aprobar): que los singletons y servicios en segundo plano (`FriendPresenceReporter`, los `BackgroundService` de partidas y salas) sigan con `IServiceScopeFactory`, porque ahí ningún framework abre un ámbito y es el patrón documentado por Microsoft para consumir un servicio con ámbito desde un singleton; D-060j quedaría vigente solo para ellos. José lo revisa en T-88a.
- descartado: que el módulo de datos cree su propio `DbContext` por operación con `IDbContextFactory`: complica el `UnitOfWork` (varios repositorios de un caso de uso deben compartir contexto y transacción) y no hace falta si el framework ya da el ámbito.
- dónde vive: código en `src/Bastion.Server.Host/*/…Service.cs` y `ServiceRegistration.cs` (T-88a); la excepción en `estandar/texto/seccion-10-inyeccion-de-dependencias.md` 10.3.1 se reescribe al cerrar T-88a.
