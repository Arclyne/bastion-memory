---
tipo: decision
id: D-257j
fecha: 2026-12-08
autor: jose
estado: vigente
tema: estandar
---
# D-257j · El guardado se prueba como un efecto propio
- sobre: 12, E-91, [[T-89a-revisar-los-adaptadores-falsos-de-las|T-89a]], [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]], [[D-254a-cada-capa-se-prueba-aislada-con|D-254a]]
- Jose decidió (2026-12-08): `FakeUnitOfWork` se queda sin lógica nueva. Lo que guarda cada servicio se revisa en una prueba propia que mira `SaveCount`, porque D-250a separa «lo que guarda» y «la transacción» de los otros efectos. Aplica a los 9 servicios que hoy no tienen ninguna: `GuestEntryService`, `PasswordChangeService`, `TwoFactorSettingsService`, `TwoFactorVerifier`, `FriendRequestService`, `PlayerReportService`, `ProfileEditService`, `AccountRegistrationService` y `LogoutService`.
- porqué:
  - En una copia de main, quitar cualquiera de sus 27 `SaveChanges` no hizo fallar ninguna de las 781 pruebas, porque los repositorios falsos guardan al momento.
  - Con EF Core lo agregado llega a la base al llamar a `SaveChanges` ([Basic SaveChanges](https://learn.microsoft.com/en-us/ef/core/saving/basic), «Adding Data») y una transacción que falla no deja nada ([Transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions), «Default transaction behavior»).
- descartado: que el fake guarde solo al llamar a `SaveChanges` y deshaga las transacciones. Mete lógica en el fake y en sus 15 repositorios ([Best practices for writing unit tests](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices), «Avoid coding logic in unit tests») y se acerca a la base en memoria que EF Core desaconseja ([Choosing a testing strategy](https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy), «In-memory as a database fake»).
- no cubre: que se guarde lo correcto; eso pide pruebas contra SQL Server (T-93j).
- dónde vive: revisión en [[revision-fakes-application]], decisión 3 y sección 7. Aplicada con commit en la rama local `review-application-fakes`, sin subir (D-261j).
