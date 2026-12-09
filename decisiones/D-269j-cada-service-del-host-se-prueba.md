---
tipo: decision
id: D-269j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: estandar
reglas: E-89, E-90, E-91
---
# D-269j · Cada service del Host se prueba aislado con un fake a mano de su puerto
- sobre: 12, [[D-254a-cada-capa-se-prueba-aislada-con|D-254a]], [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]], T-90a, T-69j
- Jose decidió (2026-12-09): aplicar D-254a con T-90a («Sí, sigue con T-90a»).
- Claude eligió (sin aprobar):
  - Prueba modelo `MatchHistory/TestMatchHistoryService` en `tests/Bastion.Server.Host.Tests`: crea el service con `new`, con `FakePlayedMatchService` y un reloj fijo, sin CoreWCF ni contenedor. 22 casos: un caso por valor de cada filtro (4 modos, 5 finales); lo que recibe la aplicación (token, página y hora en una tupla); entrada mal formada (token nulo, selección nula, página negativa, modo y final desconocidos); cada excepción que documenta el puerto y la de la base, sin el mensaje de la base; y lo que devuelve (números de página, la entrada de una clasificatoria abandonada en una tupla, la privada sin elo).
  - El fake sigue a D-255j: `PageAnswer`, `Failure` y `Received…`. `FakeDbException : DbException` y `FixedTimeProvider : TimeProvider` van en `Fakes/`, sin paquete nuevo. El doble de la prueba del ámbito por llamada pasa a `TrackedPlayedMatchService`.
  - Criterio para los demás services: por operación, lo que recibe el puerto, la entrada mal formada que rechaza el Host, cada excepción del `<exception>` del puerto (menos `ArgumentNullException`) y lo que devuelve.
- porqué:
  - [Best practices for writing unit tests](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices): «Characteristics of good unit tests» (rápidas y aisladas, sin base de datos); «Avoid infrastructure dependencies» (esas dependencias son para pruebas de integración, por eso la del `MockDatabase` va aparte); «Unit testing terminology» (un stub es un reemplazo que controla la prueba); «Validate private methods with public methods» (los traductores se prueban por la operación pública); «Avoid multiple Act tasks» (una llamada por prueba).
  - [What is the TimeProvider class](https://learn.microsoft.com/en-us/dotnet/standard/datetime/timeprovider-overview): «Custom implementation» (derivar de `TimeProvider` y sobrescribir `GetUtcNow`); «FakeTimeProvider implementation» (vive en un paquete NuGet aparte, que no se agrega).
  - [DbException Class](https://learn.microsoft.com/en-us/dotnet/api/system.data.common.dbexception), «Remarks»: es abstracta y es la base de las excepciones de cada proveedor; el fake llega al mismo `catch (DbException)`.
  - [xUnit1045](https://xunit.net/xunit.analyzers/rules/xUnit1045), «Reason for rule»: una fila que no se serializa no se puede correr sola; por eso las selecciones mal formadas son pruebas `[Fact]` y no un `TheoryData<MatchHistorySelection?>`.
  - Sin fuente oficial: que `Assert.Throws` revisa el tipo exacto (no lo dice ninguna página de xunit.net). Se comprobó con una mutación.
- se deja igual: `TestPerCallScope` con CoreWCF real (D-265j); las pruebas del cliente del lote 2 en `communication-tests` (D-262j), que ya usan un servicio falso del contrato (D-254a).
- descartado: levantar CoreWCF en cada prueba (es integración); una prueba por campo de la entrada (D-250a junta los datos de un mismo efecto).
- comprobado (2026-12-09): la solución compila sin avisos y pasan 2,398 pruebas (Host 26). En una copia se rompieron a propósito `MatchHistoryService`, `MatchHistoryTranslator` y `SessionTranslator`, un cambio a la vez (21 cambios: cada `catch`, cada motivo, filtros, página, token, hora, elo, lugar, fechas y rival); las pruebas detectaron los 21. Con «la base manda una falla con tipo» falla `…_ThrowsUntypedFault`: así se comprobó que `Assert.Throws` revisa el tipo exacto.
- dónde vive: rama local `host-isolated-tests` desde `host-constructor-ports` (necesita el proyecto de pruebas del Host); con commit el 2026-12-09 junto con el lote 4 (D-270j), subida el 2026-12-09 en la rama `host-isolated-tests`, con el [PR 88](https://github.com/Arclyne/bastion/pull/88) hacia main.
