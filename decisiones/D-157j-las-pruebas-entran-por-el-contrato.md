---
tipo: decision
id: D-157j
fecha: 2026-12-08
autor: jose
estado: reemplazada en parte por D-254a
tema: estandar
---
# D-157j · Las pruebas entran por el contrato y salen a un MockDatabase
- sobre: 12, E-91, [[D-156j-las-pruebas-de-comunicacion-se-proponen|D-156j]]; [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]]
- Jose decidió (2026-12-08):
  - Las pruebas siguen el mismo camino que el programa: adaptador de entrada → aplicación → adaptador de salida → base de datos. Los adaptadores de prueba usan las mismas interfaces que los reales.
  - Servidor: la prueba llama al servicio real del Host por su contrato (`IMatchHistoryService`, la interfaz que usa el cliente). Corren el Host, la aplicación y el dominio reales. Los adaptadores de salida son repositorios en memoria que implementan las mismas interfaces que los de EF Core (`IUnitOfWork`, `I…Repository`) y guardan en un `MockDatabase`.
  - Cliente: la prueba usa el cliente de red real, y un servicio falso implementa el mismo contrato que el Host (como `FakeMatchHistoryService : IMatchHistoryService`). Las pruebas pasan por los clientes, no llaman directo a los traductores.
  - Los 39 `Fake…` de `Bastion.Server.Application.Tests` se quedan; el `MockDatabase` es solo para las pruebas nuevas.
- porqué: así la prueba ejercita el Host, que no tiene pruebas, con la aplicación real, sin WCF ni SQL Server. Cambiar solo `AddBastionAdapters` por `AddBastionTestAdapters` deja el resto armado igual que en `Program.cs`.
- Claude eligió (sin aprobar):
  - los nombres `MockDatabase` (el que dio José; en Meszaros sería un *fake*) e `InMemory…Repository`;
  - `DummyPort` (sobre `DispatchProxy`) para los puertos que todavía no tienen adaptador en memoria; lanza `NotSupportedException` y se borra cuando ya no quede ninguno;
  - asignar `AccountId`, `SessionId` y `MatchId` por reflexión, como EF Core; comparar textos sin distinguir mayúsculas, como la intercalación de la base;
  - `FixedTimeProvider` en lugar de mover `ManualTimeProvider`; los adaptadores dentro de `Bastion.Server.Host.Tests/TestAdapters`; `FrameworkReference` a `Microsoft.AspNetCore.App` en el proyecto de pruebas (quita el aviso NU1902);
  - prueba modelo del servidor: `TestMatchHistoryService`, 4 pruebas. Prueba modelo del lote 2: `TestMatchHistoryClient` con `[MemberData]` de todos los valores (`EnumTheoryData.ListAllValues`), y se borra `TestMatchHistoryContractTranslator`, que repetía sus casos.
- descartado: el doble genérico `FakePortDispatchProxy<TPort>` y el proyecto `tests/Bastion.TestDoubles` de D-156j (la aplicación ya no se reemplaza); el lote 2 anterior, que llamaba directo a los traductores y comparaba los nombres de todos los valores en una sola prueba (`EnumTranslation`), porque D-250a pide un caso por valor; que la prueba reemplace al Host y llame a `IPlayedMatchService`; migrar los 39 `Fake…` existentes.
- no cubre: el `MockDatabase` no hace cumplir `SaveChanges`, no deshace transacciones y no tiene llaves foráneas ni índices únicos. Eso pide pruebas contra un SQL Server real.
- dónde vive: propuesta completa en [[propuesta-pruebas-adaptadores]] (copia para trabajar en `bastion2.0/context/revision-pruebas/propuesta-pruebas/plan-adaptadores-de-prueba.md`). Probada en una copia sobre la rama `communication-tests`: compila sin avisos, pasan las 4 pruebas del Host y las 1,034 del cliente, y 8 cambios hechos a propósito los detectó cada uno su prueba. Nada escrito en el repositorio.
