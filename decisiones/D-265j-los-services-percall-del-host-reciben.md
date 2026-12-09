---
tipo: decision
id: D-265j
fecha: 2026-12-08
autor: jose
estado: vigente
tema: estandar
reglas: E-83
---
# D-265j · Los services PerCall del Host reciben su puerto por constructor
- sobre: 10.3.1, [[D-253a-los-services-del-host-reciben-los|D-253a]], T-88a
- Jose decidió (2026-12-08): aplicar D-253a («Sí, sigue con T-88a»).
- Claude eligió (sin aprobar):
  - Los 16 services `PerCall` de `src/Bastion.Server.Host` reciben por constructor los puertos de Application que usan (de uno a cuatro; `MatchService` recibe cuatro) y ya no tienen `IServiceScopeFactory`, `CreateScope` ni `GetRequiredService`. `ServiceRegistration` no cambia: los services siguen con `AddTransient` y los puertos con `AddScoped`.
  - Los métodos `…InRequestScope` que solo llamaban al puerto desaparecen y la llamada queda en la lambda que ya existía. Los que además traducen la respuesta se renombran a `…ThroughApplication`.
  - Proyecto nuevo `tests/Bastion.Server.Host.Tests` (será también el de T-90a), con `Hosting/TestPerCallScope`: levanta el `MatchHistoryService` real en CoreWCF sobre NetTcp con un puerto falso `AddScoped`, hace 6 llamadas en paralelo por un solo canal y revisa que hubo 6 puertos distintos y 6 `Dispose`. Otra prueba revisa por reflexión que ningún service `PerCall` reciba `IServiceScopeFactory` ni `IServiceProvider`. Mutaciones: con `PerSession` o `Single` fallan las dos primeras; con el `MatchHistoryService` de main falla la de reflexión.
- porqué:
  - CoreWCF, tag `v1.9.1`, [ServiceHostObjectModel.cs](https://github.com/CoreWCF/CoreWCF/blob/v1.9.1/src/CoreWCF.Primitives/src/CoreWCF/ServiceHostObjectModel.cs), `CreateDescription`, líneas 79–90: todo servicio que no es `Single` recibe un `DependencyInjectionWithLegacyFallbackInstanceProvider`. En [DependencyInjectionWithLegacyFallbackInstanceProvider.cs](https://github.com/CoreWCF/CoreWCF/blob/v1.9.1/src/CoreWCF.Primitives/src/CoreWCF/Dispatcher/DependencyInjectionWithLegacyFallbackInstanceProvider.cs), `ScopedServiceProviderExtension` crea el ámbito (línea 19), `GetInstanceFromDIWithLegacyFallback` resuelve el servicio de ese ámbito (líneas 81–94) y `ReleaseServiceScope` lo libera (líneas 74–79). Con `PerCall` hay un `InstanceContext` por llamada.
  - La carpeta `Documentation` del tag `v1.9.1` no trata la inyección de dependencias: `Walkthrough.md` no habla de `AddTransient`, `AddScoped`, constructores ni `InstanceContextMode`. La única fuente oficial de CoreWCF para esto es su código.
  - [Dependency injection guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines), «Recommendations»: «Avoid using the service locator pattern», y cuenta como otra variante «injecting a factory that resolves dependencies at runtime». Eso era `IServiceScopeFactory` en un service `PerCall`.
  - [Service lifetimes](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes), «Scoped»: «scoped services are disposed at the end of the request». Es lo que mide la prueba.
- comprobado: ningún service `PerCall` usa el puerto después de responder. `MatchGate.Run` corre la operación en el mismo hilo dentro de un `lock`; `SessionService.Subscribe` guarda en el registro el canal de callback, no el puerto; `ReportService` aplica la sanción antes de responder (D-266j). Pasan todas las pruebas (Domain 555, Application 781, Client 1036, Host 4) y la solución compila sin avisos.
- descartado: dejar una sola prueba por reflexión: no demuestra que CoreWCF abra el ámbito, solo que el código ya no lo abre.
- dónde vive: rama local `host-constructor-ports` desde main, con commit del 2026-12-09 aprobado por José; subida el 2026-12-09 en la rama `host-isolated-tests`, con el [PR 88](https://github.com/Arclyne/bastion/pull/88) hacia main. Probada en el juego el 2026-12-08 con servidor local y dos clientes: entrar, ranking, amigos (solicitud, aceptar y eliminar), chat general y privado, perfil, historial, ajustes, sala por código y por reto, reporte, emparejamiento (buscar y cancelar), una partida privada completa (movimientos, muro, chat, tablas) y una clasificatoria con abandono, y salir; el servidor no registró errores. Sin probar en el juego: el registro de cuentas (`RegistrationService`), cambiar la contraseña y activar o desactivar la verificación en dos pasos.
