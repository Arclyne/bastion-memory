---
tipo: decision
id: D-259j
fecha: 2026-12-08
autor: jose
estado: vigente
tema: estandar
---
# D-259j · Los fakes que solo responden y anotan se quedan igual
- sobre: 12, [[T-89a-revisar-los-adaptadores-falsos-de-las|T-89a]], [[D-254a-cada-capa-se-prueba-aislada-con|D-254a]]
- Jose decidió (2026-12-08): se quedan igual los 28 fakes que solo devuelven lo que la prueba les da y anotan lo que reciben:
  - repositorios: `FakeMatchRepository`, `FakePlayedMatchRepository`, `FakeRoomRepository`, `FakeModeStatisticRepository`, `FakeFriendshipRepository`, `FakeGameModeRepository`, `FakeBannedWordRepository` y `FakeModerationLogRepository`;
  - avisos: los 9 `Fake…Notifier`, `FakeChatBroadcaster` y `FakePlayerPresence`;
  - el resto: `FakeFriendCodeGenerator`, `FakeRoomCodeGenerator`, `FakeSessionTokenGenerator`, `FakeVerificationCodeGenerator`, `FakeTurnOrderShuffler`, `FakeTwoFactorProvider`, `FakePasswordHasher`, `FakeProfilePhotoFolder` y `FakeVerificationEmailSender`.
  - También se quedan los filtros simples de `FakeSanctionRepository`, `FakeSocialLinkRepository`, `FakeFriendRequestRepository` y `FakeReportRepository.ListPending`.
- porqué: [Best practices for writing unit tests](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices), «Unit testing terminology»: son stubs que la prueba controla, con un registro de lo recibido, y no repiten reglas de las consultas. Todos implementan solo la interfaz de su puerto; sus miembros públicos de más sirven para preparar o revisar la prueba.
- Claude eligió (sin aprobar): anotar que `FakeModeStatisticRepository.CountQualifiedAhead` devuelve -1 si la estadística no está en la lista, y la consulta real nunca da negativo. No revisé si alguna prueba llega a ese caso.
- dónde vive: revisión en [[revision-fakes-application]], secciones 3 y 6.
