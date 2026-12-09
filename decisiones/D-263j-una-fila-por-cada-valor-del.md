---
tipo: decision
id: D-263j
fecha: 2026-12-08
autor: jose
estado: vigente
tema: estandar
---
# D-263j · Una fila por cada valor del motivo con MemberData
- sobre: 12, [[D-262j-los-motivos-de-rechazo-se-prueban|D-262j]], [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]]
- Jose decidió (2026-12-08): usar la prueba modelo del lote 2. `EnumTheoryData.ListAllValues<TEnum>()` arma una fila por cada valor con `Enum.GetValues<TEnum>()`, y la teoría la recibe con `[MemberData]`. Si el contrato gana un valor, aparece su fila sin tocar la prueba.
- porqué:
  - D-250a pide un caso por valor del enum.
  - [xUnit1042](https://xunit.net/xunit.analyzers/rules/xUnit1042), «Reason for rule»: `TheoryData<>` «provides a type-safe way to provide member data for theories».
  - [Enum.GetValues](https://learn.microsoft.com/en-us/dotnet/api/system.enum.getvalues), sobrecarga `GetValues<TEnum>()`: «Retrieves an array of the values of the constants in a specified enumeration type». Existe en .NET 10.
- Claude eligió (sin aprobar): la aserción compara nombres (`reason.ToString()` con el motivo que devuelve el cliente), porque el contrato y el cliente usan los mismos. La excepción es `SearchRejectionReason.InvalidOptions`, que en el cliente es `InvalidChoice`; esa teoría lleva las parejas escritas a mano y no crece sola.
- descartado: una fila `[InlineData]` escrita a mano por valor, porque no avisa cuando el contrato gana un valor.
- dónde vive: `tests/Bastion.Client.Tests/EnumTheoryData.cs`, commit en la rama `communication-tests`, juntada en `host-isolated-tests`; subida el 2026-12-09 en la rama `host-isolated-tests`, con el [PR 88](https://github.com/Arclyne/bastion/pull/88) hacia main.
