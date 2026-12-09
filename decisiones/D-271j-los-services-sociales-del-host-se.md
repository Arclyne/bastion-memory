---
tipo: decision
id: D-271j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: estandar
reglas: E-45, E-46, E-74, E-89, E-90, E-91
---
# D-271j · Los services sociales del Host se prueban con el criterio de D-269j
- sobre: 12, [[D-269j-cada-service-del-host-se-prueba|D-269j]], [[D-270j-los-services-de-cuentas-del-host|D-270j]], [[D-254a-cada-capa-se-prueba-aislada-con|D-254a]], [[D-255j-los-fakes-de-application-no-copian|D-255j]], T-90a, T-69j
- Jose decidió (2026-12-09): seguir con el lote 5 («Sí, sigue con el lote 5»).
- Claude eligió (sin aprobar):
  - 276 casos en `tests/Bastion.Server.Host.Tests`: `Chat/TestChatService` (32), `PrivateChat/TestConversationService` (36), `Leaderboards/TestLeaderboardService` (29), `Friends/TestFriendshipService` (69), `Profiles/TestProfileService` (70) y `Reports/TestReportService` (40).
  - 14 fakes nuevos en `Fakes/` con la forma de D-255j, uno por puerto, y tres ayudas: `FakeChatLines` (la línea vacía del espía), `FakeMessages` y `FakeUnsupportedCall`.
  - `Message.MessageId` tiene `private set` porque el id lo pone la base. `FakeMessages` lo asigna por reflexión, para que el recibo y los mensajes lleven un id distinto de cero y la prueba note si el Host lo pierde.
  - `IRoomKeeper`, `IMatchmakingPool` e `IMatchAbandonmentService` tienen muchos miembros que `ReportService` no usa. En sus fakes solo responde lo que usa el reporte (`Leave`, `TryRemove`, `AbandonForSanction`). Lo demás lanza `NotSupportedException`, así una llamada que no se esperaba hace fallar la prueba. El lote 6 los completa.
  - Cuando dos operaciones de un puerto reciben los mismos datos (enviar, aceptar, rechazar y cancelar una solicitud; abrir y marcar leída una conversación), el fake cuenta las llamadas de cada una y la prueba de la petición incluye ese conteo. Sin él, llamar a la operación equivocada no lo detecta ninguna prueba.
  - En `ReportService` también se prueba lo que pasa después de una sanción: se avisa la sanción y, si es de cuenta, el jugador sale de la búsqueda, de la sala y de la partida. Si la sala o la partida fallan, no sale ninguna falla al cliente y la sanción se avisa igual.
  - Una hora guardada sin `Kind` vuelve marcada como UTC. Una razón de reporte que no existe en el contrato llega a la aplicación como un valor fuera del enum (`Enum.IsDefined` falso), porque el Host no la rechaza: la rechaza la aplicación. La sanción avisada se compara con `Assert.Same`, porque `Sanction` es una entidad y se revisa que sea la misma.
- porqué:
  - [Specifying and Handling Faults in Contracts and Services](https://learn.microsoft.com/en-us/dotnet/framework/wcf/specifying-and-handling-faults-in-contracts-and-services), «Error Handling Overview», igual que en D-270j: cada `catch` tiene prueba y las fallas de la base revisan que no salga el mensaje de la base.
  - [Best practices for writing unit tests](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices), «Unit testing terminology»: un mock es un fake contra el que se hace el `Assert` para decidir si la prueba pasa. Así se usan los contadores por operación. «Avoid multiple Act tasks», igual que en D-269j.
  - [NotSupportedException](https://learn.microsoft.com/en-us/dotnet/api/system.notsupportedexception), «Throw a NotSupportedException exception»: se lanza cuando se implementa una interfaz y algunos métodos no tienen una implementación con sentido (E-74, excepción predefinida).
  - [PropertyInfo.SetValue](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.propertyinfo.setvalue) pone el valor de una propiedad por reflexión. [Generated Values](https://learn.microsoft.com/en-us/ef/core/modeling/generated-properties), «Primary keys»: por convención, una llave `long` no compuesta tiene un valor que genera la base. Por eso el dominio no deja asignar el id.
  - [DateTime.SpecifyKind](https://learn.microsoft.com/en-us/dotnet/api/system.datetime.specifykind): crea la misma hora con otro `Kind`, sin convertir la zona. [Enum.IsDefined](https://learn.microsoft.com/en-us/dotnet/api/system.enum.isdefined): dice si un valor existe en el enum.
  - `Assert.Same`, según el código de xUnit ([IdentityAsserts.cs](https://github.com/xunit/assert.xunit/blob/main/IdentityAsserts.cs)): «Verifies that two objects are the same instance.» La página de comparaciones de xunit.net llega vacía al leerla, así que la cita es el código.
  - Sin fuente oficial: que `PropertyInfo.SetValue` pueda usar un `set` privado (la página solo dice que en .NET Framework hacía falta permiso). Se comprobó: las pruebas que esperan el id puesto por `FakeMessages` pasan.
- se deja igual: el criterio y las convenciones de D-269j y D-270j (fake a mano, reloj fijo, una aserción, los datos de un mismo efecto en una tupla, los arreglos fuera de la tupla, una fila por valor de cada tabla de traducción, «no lanza nada» para las fallas que el Host solo registra).
- fuera de este lote: los traductores de avisos (`ToLobbyChatNotification`, `ToMatchChatNotification`, `ToPrivateMessageNotification`, `ToPresenceNotification`, `ToRequestNotification`, `ToFriendshipStartedNotification`, `ToSanctionAppliedNotification`) y `FriendPresenceReporter`. No los usan estos services sino el registro de canales y el aviso de presencia. Tampoco se prueba la línea de bitácora que se escribe solo cuando el jugador sí estaba buscando partida, porque no cambia nada que se pueda observar.
- descartado: llenar ya las respuestas de `IRoomKeeper` (`RoomSnapshot` solo se crea desde una `WaitingRoom`; lo decide el lote 6, que es el que las necesita).
- comprobado (2026-12-09): la solución compila sin avisos y pasan 2,855 pruebas (Host 483). En una copia del código se hicieron 213 cambios a propósito en los seis services y sus traductores, y las pruebas detectaron los 213.
- dónde vive: rama local `host-isolated-tests`; José aprobó el commit (2026-12-09), subida el 2026-12-09 en la rama `host-isolated-tests`, con el [PR 88](https://github.com/Arclyne/bastion/pull/88) hacia main.
