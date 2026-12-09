---
tipo: decision
id: D-264j
fecha: 2026-12-08
autor: jose
estado: vigente
tema: estandar
---
# D-264j · Las filas de motivos de los traductores pasan al cliente
- sobre: 12, [[D-262j-los-motivos-de-rechazo-se-prueban|D-262j]], [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]]
- Jose decidió (2026-12-08): con la prueba modelo del lote 2, borrar `TestMatchHistoryContractTranslator`, porque repetía las pruebas del cliente.
- Claude eligió (sin aprobar): hacer lo mismo con los demás. Se quitan 45 casos que solo revisaban un motivo que ahora revisa la prueba del cliente: 38 de los traductores (cuenta, chat, amigos, ranking, registro, salas e historial) y 7 de clientes que tenían una prueba por motivo. Se quedan las que revisan otros datos: intentos restantes, minutos de espera, campos rechazados y sugerencias de apodo.
- porqué:
  - D-250a: un escenario y un efecto van en una sola prueba.
  - [Unit testing best practices for .NET](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices), «Validate private methods with public methods»: «In most cases, you don't need to test a private method in your code.» Los traductores son públicos, pero solo los usan los clientes de red, así que se prueban por el método del cliente.
- abierto: si José prefiere conservarlas, se recuperan de main.
- dónde vive: commit en la rama `communication-tests`, juntada en `host-isolated-tests`; subida el 2026-12-09 en la rama `host-isolated-tests`, con el [PR 88](https://github.com/Arclyne/bastion/pull/88) hacia main.
