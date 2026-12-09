---
tipo: decision
id: D-270j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: estandar
reglas: E-45, E-46, E-89, E-90, E-91
---
# D-270j · Los services de cuentas del Host se prueban con el criterio de D-269j
- sobre: 12, [[D-269j-cada-service-del-host-se-prueba|D-269j]], [[D-254a-cada-capa-se-prueba-aislada-con|D-254a]], [[D-255j-los-fakes-de-application-no-copian|D-255j]], T-90a, T-69j
- Jose decidió (2026-12-09): seguir con el lote 4 («Sí, sigue con el lote 4»).
- Claude eligió (sin aprobar):
  - 181 casos en `tests/Bastion.Server.Host.Tests`: `Accounts/TestAccountService` (43), `Accounts/TestAccountSettingsService` (20), `Accounts/TestTwoFactorService` (67), `Registrations/TestRegistrationService` (45) y `Sessions/TestSessionService` (6). Cada service se crea con `new`, con el fake de su puerto y `FixedTimeProvider`.
  - Siete fakes nuevos en `Fakes/` con la forma de D-255j (`…Answer`, `Failure`, `Received…`, y `CallCount` donde la prueba revisa que no se llame al puerto). `FakeFailure.ThrowIfSet` lanza la falla en todos, también en `FakePlayedMatchService`, para no repetir el mismo bloque (E-46). `FakeConnections` guarda los valores vacíos de los espías.
  - Cada tabla de traducción (motivo de la aplicación a motivo del contrato) es un `TheoryData` de pares, una fila por valor del enum de la aplicación. Un valor fuera del enum debe dar `ArgumentOutOfRangeException` (E-45).
  - Además del `<exception>` del puerto, se prueba cada `catch` que tiene el Host (`DbUpdateException`, `CryptographicException`, `ConcurrentChangeException`, `DuplicateAccountFieldException`, `FriendCodeUnavailableException`): sin prueba, quitar ese `catch` no lo detecta nada.
  - Las operaciones de un solo sentido (`AbandonLogIn`, `AbandonEnablingTwoFactor`, `AbandonDisablingTwoFactor`) se prueban con «no lanza nada» ante cada falla que el Host solo registra, y con «no llama al puerto» cuando falta el token o el dispositivo.
  - `SessionService.Subscribe` se prueba solo hasta el verificador: registrar el canal pide `OperationContext.Current.GetCallbackChannel`, que solo existe dentro de una llamada real de CoreWCF. Lo que recibe el verificador se revisa con el verificador rechazando la sesión. `KeepAlive` tiene una prueba: no lanza nada.
  - Un arreglo no va dentro de la tupla de una aserción: xUnit lo compara por referencia y la prueba falla con los mismos elementos. Por eso los campos rechazados, las sugerencias de apodo y la versión de los términos tienen cada uno su prueba.
- porqué:
  - [Specifying and Handling Faults in Contracts and Services](https://learn.microsoft.com/en-us/dotnet/framework/wcf/specifying-and-handling-faults-in-contracts-and-services), «Error Handling Overview»: el servicio convierte las excepciones en fallas SOAP y la falla lleva solo lo que el cliente necesita saber. Por eso cada `catch` tiene prueba y las fallas de la base revisan que no salga el mensaje de la base.
  - [One-Way Services](https://learn.microsoft.com/en-us/dotnet/framework/wcf/feature-details/one-way-services), introducción: no hay mensaje de respuesta que lleve el error de vuelta al cliente. Por eso los abandonos solo registran la falla y la prueba revisa que no salga nada.
  - [Best practices for writing unit tests](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices), «Avoid infrastructure dependencies»: el camino de `Subscribe` que pide el canal de vuelta necesita CoreWCF real, así que es de integración. «Characteristics of good unit tests» y «Avoid multiple Act tasks», igual que en D-269j.
  - Sin fuente oficial: que `OperationContext.Current` sea nulo fuera de una llamada (la página de la propiedad no lo dice) y que xUnit compare por referencia un arreglo dentro de una tupla. Las dos cosas se comprobaron: las pruebas esperan la dirección `0.0.0.0` que da `CallerAddress` sin contexto y pasan, y las dos pruebas con arreglo en la tupla fallaron.
- se deja igual: el criterio y las convenciones de D-269j (fake a mano, reloj fijo, una aserción, los datos de un mismo efecto en una tupla); `TestPerCallScope`; las pruebas del cliente del lote 2.
- descartado: armar un `OperationContext` a mano para `Subscribe` (sería probar CoreWCF, no la traducción del Host).
- comprobado (2026-12-09): la solución compila sin avisos y pasan 2,579 pruebas (Host 207). En una copia se rompieron a propósito los cinco services, sus traductores y `SessionTranslator`, un cambio a la vez (121 cambios: cada `catch`, cada motivo cruzado, cada revisión de entrada nula, los recortes de texto, la fecha de nacimiento, la hora, los datos que vuelven y los abandonos que dejan salir una falla); las pruebas detectaron los 121.
- dónde vive: rama local `host-isolated-tests`, en el mismo commit que el lote 3 (José lo aprobó el 2026-12-09: «Sí, haz el commit»), subida el 2026-12-09 en la rama `host-isolated-tests`, con el [PR 88](https://github.com/Arclyne/bastion/pull/88) hacia main.
