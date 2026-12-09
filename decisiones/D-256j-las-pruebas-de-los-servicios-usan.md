---
tipo: decision
id: D-256j
fecha: 2026-12-08
autor: jose
estado: vigente
tema: estandar
---
# D-256j · Las pruebas de los servicios usan el verificador de sesión real
- sobre: 12, [[T-89a-revisar-los-adaptadores-falsos-de-las|T-89a]], [[D-254a-cada-capa-se-prueba-aislada-con|D-254a]], Q-23j
- Jose decidió (2026-12-08): las pruebas de los servicios de Application usan el `SessionVerifier` real sobre el `FakeUnitOfWork` y el `FakeSessionTokenGenerator` que ya tienen, con un método de ayuda que arma la cuenta y la sesión abierta. `FakeSessionVerifier` deja de usarse en las 20 clases de prueba que lo usan. Antes de aplicarlo se le pregunta a Angel (Q-23j).
- porqué: D-254a pide que Application salga solo a fakes de los puertos de salida, y `SessionVerifier` es código de Application. [Best practices for writing unit tests](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices), «Use helper methods instead of Setup and Teardown»: un método de ayuda arma el escenario sin preparación compartida.
- Claude eligió (sin aprobar): preguntar a Angel antes de cambiar las 20 clases, porque el Host también usa `ISessionVerifier` como puerto de entrada.
- descartado: dejar `FakeSessionVerifier`. [Testing in .NET](https://learn.microsoft.com/en-us/dotnet/core/testing/), «Unit tests», lo permitiría (prueba un componente por separado), pero va contra el texto de D-254a.
- dónde vive: revisión en [[revision-fakes-application]], decisión 2. Sin aplicar.
