---
tipo: decision
id: D-258j
fecha: 2026-12-08
autor: jose
estado: vigente
tema: estandar
---
# D-258j · Las clases públicas de ayuda de Application se prueban directo
- sobre: 12, [[T-89a-revisar-los-adaptadores-falsos-de-las|T-89a]], [[D-254a-cada-capa-se-prueba-aislada-con|D-254a]]
- Jose decidió (2026-12-08): se quedan las cinco clases de prueba que prueban directo una clase pública de ayuda de Application: `TestPlayerDirectory`, `TestRankingPaging`, `TestChatMuteStatus`, `TestPlayerIdentity` y `TestRankingFilter` (18 pruebas). Las otras 37 clases de prueba ya entran por un puerto de entrada que usa el Host, y Application no tiene `InternalsVisibleTo`.
- porqué: son componentes públicos con reglas propias, como las clases de Domain. [Testing in .NET](https://learn.microsoft.com/en-us/dotnet/core/testing/), «Unit tests»: una prueba unitaria prueba un componente o método por separado. [Best practices for writing unit tests](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices), «Validate private methods with public methods», habla de métodos privados, no de clases públicas.
- descartado: pasar sus casos a las pruebas del servicio que las usa (más preparación en cada caso y la misma cobertura).
- dónde vive: revisión en [[revision-fakes-application]], decisión 4.
