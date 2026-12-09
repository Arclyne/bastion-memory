---
tipo: decision
id: D-262j
fecha: 2026-12-08
autor: jose
estado: vigente
tema: estandar
---
# D-262j · Los motivos de rechazo se prueban por el cliente de red real
- sobre: 12, [[D-254a-cada-capa-se-prueba-aislada-con|D-254a]], [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]], [[T-90a-probar-el-host-y-el-cliente|T-90a]], [[T-69j-adaptar-la-propuesta-de-pruebas-por|T-69j]]
- Jose decidió (2026-12-08): hacer el lote 2 de las pruebas de comunicación («continúa con el siguiente batch»). Cada motivo de rechazo del contrato se prueba entrando por el cliente de red real, con un servicio falso escrito a mano que implementa el contrato y lanza la falla. Son las 17 enumeraciones de motivos (94 valores) en 15 clientes, más una prueba por enumeración con un valor que el contrato no tiene.
- porqué:
  - Es la parte del cliente de T-90a: D-254a pide probar el cliente de red contra un servicio falso que implementa el contrato.
  - [Unit testing best practices for .NET](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices), «Unit testing terminology»: el servicio falso es un stub, «a controllable replacement for an existing dependency».
  - Valor desconocido: [ArgumentOutOfRangeException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception), resumen de la clase: se lanza cuando el valor de un argumento queda fuera de los valores permitidos.
- Claude eligió (sin aprobar):
  - Nueve servicios falsos nuevos en `tests/Bastion.Client.Tests/Fakes` (`FakeFriendshipService`, `FakeMatchService`, `FakeRoomService`, etc.) con la propiedad `Failure`. Si no hay falla, sus operaciones devuelven un objeto vacío.
  - Una operación por cliente, la que más da ese motivo: `SendFriendRequest`, `JoinRoom`, `SaveProfile`, `PlaceWall`, `OfferDraw`, etc.
  - `RoomRejectionReason` se prueba en `RoomClient` y en `RoomInvitationClient`, porque cada uno atrapa la falla por su cuenta.
- se queda igual: `FakeServiceChannel`, los `Fake…Client` de los view models, las pruebas de los traductores que revisan otros datos, y las fallas sin motivo (`InvalidSessionFault`, `IllegalMoveFault`…), que van en el lote 7.
- comprobado: compila sin avisos y pasan las 1,126 pruebas del cliente (había 1,036). En una copia se rompieron a propósito 54 cosas y cada una hizo fallar su prueba: cruzar dos motivos en cada traductor (17), que cada cliente deje de atrapar su falla (19), cambiar la excepción del valor desconocido (17) y que el contrato gane un motivo nuevo (1).
- dónde vive: commit en la rama `communication-tests`, juntada en `host-isolated-tests`; subida el 2026-12-09 en la rama `host-isolated-tests`, con el [PR 88](https://github.com/Arclyne/bastion/pull/88) hacia main.
