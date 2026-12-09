---
tipo: decision
id: D-255j
fecha: 2026-12-08
autor: jose
estado: vigente
tema: estandar
---
# D-255j · Los fakes de Application no copian las reglas de las consultas
- sobre: 12, [[T-89a-revisar-los-adaptadores-falsos-de-las|T-89a]], [[D-254a-cada-capa-se-prueba-aislada-con|D-254a]], [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]]
- Jose decidió (2026-12-08): los métodos de los fakes de `Bastion.Server.Application.Tests` que repiten una regla del juego de la consulta real pasan a stubs: la prueba dice qué devuelven y el fake no filtra. Son `FakeReportRepository` (`HasDuplicate` y `ListSubmissionTimes`), `FakeAccessLogRepository.ListGuestEntryTimesAfter`, `FakeVerificationCodeRepository` (`FindPending` y `ListPending`), `FakeSessionRepository.ListOpen`, `FakeAccountRepository.SearchPlayerIdentities` y los tres de `FakeMessageRepository`. Los filtros simples por identificador se quedan (D-259j). Las consultas reales se prueban contra SQL Server aparte (T-93j).
- porqué:
  - [Best practices for writing unit tests](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices), «Unit testing terminology»: un stub es un reemplazo que la prueba controla; y «Avoid coding logic in unit tests»: la lógica en el código de prueba trae errores.
  - [Choosing a testing strategy](https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy), «Repository pattern»: al reemplazar el repositorio, sus consultas no quedan probadas y necesitan pruebas contra la base real.
  - En main dos copias ya difieren de la consulta real: `FakeMessageRepository` no filtra el canal de amigos y `FakeAccountRepository.SearchPlayerIdentities` no aplica `FilterActivePlayers`.
- descartado: dejar las copias y corregir las dos que difieren (la regla queda en dos lugares y la real sin prueba); pasar la regla a Application (cambio de diseño, más cerca de T-91a).
- dónde vive: revisión en [[revision-fakes-application]], decisión 1. Aplicada con commit en la rama local `review-application-fakes`, sin subir (D-261j).
