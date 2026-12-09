---
tipo: referencia
verificado: 2026-12-08 (pruebas modelo compiladas y corridas en una copia de la rama communication-tests: 0 avisos, 4 pruebas del Host y 1,034 del cliente; 8 cambios hechos a propósito detectados; nada escrito en el repositorio)
---
# Propuesta de pruebas de comunicación · Plan con adaptadores de prueba

Estado: propuesta vigente, sin aprobar ([[D-157j-las-pruebas-entran-por-el-contrato|D-157j]], [[T-69j-adaptar-la-propuesta-de-pruebas-por|T-69j]]). Reemplaza a [[propuesta-pruebas-doble-generico]]. La copia para trabajar está en `bastion2.0/context/revision-pruebas/propuesta-pruebas/plan-adaptadores-de-prueba.md`.

Fecha: 8 de diciembre de 2026. Base: la rama `communication-tests` (el código actual de `main` más el lote 1). Las
pruebas de interfaz gráfica siguen fuera. Todo se probó en una copia del repositorio; en el repositorio no se cambió
nada, tú escribes los archivos.

Esta versión reemplaza el plan de lotes del documento del lote 1 a partir del lote 2. El lote 1 no cambia.

## 1. Qué cambió

Pediste que las pruebas sigan el mismo camino que el programa, y que los adaptadores de prueba usen las mismas
interfaces que los reales:

```
programa:  cliente ──IMatchHistoryService──▶ Host ──IPlayedMatchService──▶ aplicación ──IUnitOfWork──▶ EF Core ──▶ SQL Server
prueba:    prueba  ──IMatchHistoryService──▶ Host ──IPlayedMatchService──▶ aplicación ──IUnitOfWork──▶ InMemory… ──▶ MockDatabase
```

Lo que está a la izquierda de la aplicación es el **adaptador de entrada** y lo que está a la derecha es el **adaptador
de salida**. En la prueba solo cambian los dos extremos:

- **Entrada.** La prueba llama al servicio real del Host por el contrato `IMatchHistoryService`, la misma interfaz que
  usa el cliente.
- **Salida.** Los repositorios en memoria implementan las mismas interfaces que los de EF Core (`IUnitOfWork`,
  `ISessionRepository`, `IAccountRepository`…) y guardan los datos en un `MockDatabase` de listas.

En medio corren el Host, la aplicación y el dominio reales.

Del lado del cliente es lo mismo, al revés: la prueba usa el cliente de red real (`MatchHistoryClient`), y el servidor
se reemplaza por un servicio falso que implementa el mismo contrato que el Host (`FakeMatchHistoryService :
IMatchHistoryService`). `TestMatchmakingClient` y `TestMatchHistoryClient` ya están hechas así.

Con tus tres respuestas quedó así:

- **Servidor:** la prueba entra por el Host real.
- **Cliente:** las pruebas pasan por los clientes de red, no llaman directo a los traductores.
- **Los 39 `Fake…` de `Bastion.Server.Application.Tests`:** se quedan como están; el MockDatabase es solo para las
  pruebas nuevas.

### Qué deja de hacer falta

- **El doble genérico `FakePortDispatchProxy<TPort>` y el proyecto `tests/Bastion.TestDoubles`.** Su trabajo era
  reemplazar la aplicación al probar el Host. Ahora la aplicación es la real, así que no se necesitan.
- **El ayudante `EnumTranslation` del lote 2 anterior.** Comparaba los nombres de todos los valores en una sola
  prueba. La decisión de Angel sobre técnicas de prueba por capa (4 de diciembre) pide un caso por cada valor de la
  enumeración en los traductores. El lote 2 nuevo cumple eso con una teoría que arma una fila por cada valor.

## 2. Plan de lotes nuevo

| Lote | Grupo (estructura de la prueba modelo) | Proyecto | Casos aprox. |
|---|---|---|---|
| 1 | Convenciones de los contratos (aprobado) | `Bastion.Contracts.Tests` | 4 |
| **2** | **Motivos de rechazo por el cliente real: una fila por cada valor, enviada por el servicio falso** | `Bastion.Client.Tests` | 111 |
| **3** | **Adaptadores de prueba del servidor y la prueba modelo de `MatchHistoryService`** | `Bastion.Server.Host.Tests` (nuevo) | 4 |
| 4 | Fallas del servidor: una prueba por cada `catch` de cada servicio (sesión inválida, rechazo, base de datos caída) | `Bastion.Server.Host.Tests` | 117 |
| 5 | Flujos normales del servidor: lo que devuelve y lo que guarda en el MockDatabase, en pruebas separadas | `Bastion.Server.Host.Tests` | 58 |
| 6 | Notificaciones del servidor: un callback de prueba que implementa el contrato de callback | `Bastion.Server.Host.Tests` | 23 |
| 7 | Fallas del cliente: fallas sin tipo y de transporte | `Bastion.Client.Tests` | 60 |
| 8 | Flujos normales de los clientes de red que hoy no tienen pruebas | `Bastion.Client.Tests` | 46 |
| 9 | Notificaciones que reparte el cliente | `Bastion.Client.Tests` | 24 |
| 10 | Valores límite y limpieza de pruebas repetidas | los dos | 15 |

Las cifras de los lotes 4 a 10 son estimaciones hechas a partir del código. Los lotes 2 y 3 están probados en la copia
solo en su prueba modelo.

Cada lote del servidor agrega los repositorios en memoria que necesitan sus servicios. El lote 2 necesita servicios
falsos para los contratos que hoy no tienen uno: hay seis (`Account`, `Conversation`, `MatchHistory`, `Matchmaking`,
`Registration` y `Report`) y faltan unos ocho (entre ellos `Friendship`, `Leaderboard`, `Room`, `RoomInvitation`,
`Match` y `Profile`).

Los lotes 2 y 3 son independientes. Abajo van las dos pruebas modelo; puedes aprobar uno, los dos o ninguno.

## 3. Lote 3: los adaptadores de prueba del servidor

### 3.1 Qué es cada pieza

| Archivo | Papel | Interfaz que implementa |
|---|---|---|
| `MockDatabase` | las «tablas»: listas de cuentas, sesiones, modos de juego y partidas | ninguna; es la base de datos |
| `MockDatabaseException` | el error que lanza la base cuando está caída; hereda de `DbException`, la misma clase que atrapa el Host | — |
| `InMemoryUnitOfWork` | el adaptador de salida que recibe la aplicación | `IUnitOfWork` |
| `InMemoryAccountRepository`, `InMemorySessionRepository`, `InMemoryGameModeRepository`, `InMemoryPlayedMatchRepository` | consultas sobre las listas del MockDatabase | `IAccountRepository`, `ISessionRepository`, `IGameModeRepository`, `IPlayedMatchRepository` |
| `FakeSessionTokenGenerator` | el hash del token es el texto en bytes, para que la prueba sepa qué token abre qué sesión | `ISessionTokenGenerator` |
| `DummyPort` | lo que todavía no tiene adaptador de prueba: lanza `NotSupportedException` con el nombre del método si alguien lo llama | cualquiera |
| `FixedTimeProvider` | un reloj que siempre da la misma hora | `TimeProvider` |
| `TestAdaptersRegistration` | `AddBastionTestAdapters`, el gemelo de `AddBastionAdapters`, y `BuildHost`, que arma el servidor igual que `Program.cs` | — |

`BuildHost` es la pieza que hace cumplir tu regla de «mismas interfaces». Llama a los mismos `AddBastionApplication`
y `AddBastionHost` que `Program.cs`. Lo único que cambia es `AddBastionAdapters` (EF Core y SQL Server) por
`AddBastionTestAdapters` (memoria). Si mañana la aplicación pide un puerto nuevo, la prueba que use ese servicio falla
al armarlo, igual que fallaría el servidor.

### 3.2 Cómo se imita a la base real

El repositorio en memoria tiene que contestar lo mismo que el de EF Core, o la prueba miente. Para eso se copiaron
cuatro comportamientos de SQL Server:

1. **Identidad.** La base asigna `AccountId`, `SessionId` y `MatchId` al insertar. Las propiedades tienen `private
   set`, y EF Core las llena por reflexión. `MockDatabase.AssignIdentity` hace lo mismo, con un contador por tabla.
2. **Comparación de textos.** La base usa la intercalación `Modern_Spanish_100_CI_AS_SC_UTF8`, que no distingue
   mayúsculas. Por eso las búsquedas de apodo, correo y código de amigo usan `MockDatabase.TextComparison`
   (`OrdinalIgnoreCase`).
3. **Comparación de bytes.** SQL Server compara `TokenHash` por contenido. En C#, `==` entre dos arreglos compara
   referencias, así que se usa `SequenceEqual`.
4. **Orden y páginas.** `ListFinishedPage` ordena igual que el repositorio real: por `EndedAt` descendente y luego por
   `MatchId`.

Hay cosas que el MockDatabase **no** imita, y conviene saberlas:

- **`SaveChanges`.** En memoria, un cambio a un objeto se ve al instante. Si la aplicación olvida llamar
  `SaveChanges`, la prueba no lo nota.
- **Transacciones.** `RunInTransaction` no deshace nada si la acción falla a la mitad.
- **Restricciones.** No hay llaves foráneas ni índices únicos; un apodo repetido entra sin error.

Para eso harían falta pruebas contra un SQL Server real, que quedan fuera de esta propuesta.

### 3.3 La prueba modelo: `TestMatchHistoryService`

Se eligió `MatchHistoryService` porque es corto y tiene una sola operación con tres `catch`. Las cuatro pruebas
recorren un camino distinto cada una:

| Prueba | Qué hay en el MockDatabase | Camino |
|---|---|---|
| `ListMatchHistory_RivalAbandoned_ReturnsWonMatchAgainstRival` | dos cuentas, una sesión y una partida que el rival abandonó | Host → aplicación → repositorios → traductor de vuelta |
| `ListMatchHistory_UnknownToken_ThrowsInvalidSessionFault` | nada | `catch (InvalidSessionException)` |
| `ListMatchHistory_GuestSession_ThrowsMatchHistoryRejectedFault` | un invitado con sesión | `catch (GuestAccountException)` |
| `ListMatchHistory_UnreachableDatabase_ThrowsServerFault` | base caída (`IsUnreachable = true`) | `catch (DbException)` |

Paso a paso, la primera:

1. **Arrange.** Se insertan las dos cuentas, se abre la sesión del jugador con su token y se juega una partida en el
   dominio real: `Match.StartPrivate` y luego `Abandon` del rival. Así la partida termina con las reglas del juego, no
   con datos armados a mano. Después se inserta en el MockDatabase.
2. **Act.** Una sola llamada por el contrato: `_matchHistoryService.ListMatchHistory(PlayerToken, …)`.
3. **Assert.** Una sola aserción con los datos del mismo efecto (lo que devuelve): resultado, motivo de fin y rival
   de cada entrada, comparados como tupla. Si falla, xUnit muestra la tupla esperada y la que llegó.

`Assert.Throws<FaultException>` en la última prueba revisa el **tipo exacto**. Como `FaultException<T>` hereda de
`FaultException`, la prueba falla si el Host manda una falla tipada en lugar de la genérica de error del servidor.

La clase implementa `IDisposable` porque el contenedor de servicios se desecha al terminar cada prueba. Es lo mismo
que se hace con los view models: el constructor prepara y `Dispose` limpia.

### 3.4 Cómo se comprobó

En la copia: compila sin avisos, pasan las 4 pruebas nuevas y siguen pasando todas las demás (contratos 4, dominio
555, aplicación 781, cliente 1,034).

Después se rompió el código a propósito, un cambio a la vez:

| Cambio | Prueba que lo detectó |
|---|---|
| El Host deja pasar `InvalidSessionException` sin traducir | `…_UnknownToken_ThrowsInvalidSessionFault` |
| El Host deja pasar `GuestAccountException` sin traducir | `…_GuestSession_ThrowsMatchHistoryRejectedFault` |
| El Host deja pasar el error de la base sin traducir | `…_UnreachableDatabase_ThrowsServerFault` |
| La aplicación pierde la primera partida de la página | `…_RivalAbandoned_ReturnsWonMatchAgainstRival` |
| La aplicación acepta sesiones de invitado | `…_GuestSession_ThrowsMatchHistoryRejectedFault` |

Cada cambio lo detectó una sola prueba, la que corresponde.

### 3.5 Un aviso que apareció

Sin `<FrameworkReference Include="Microsoft.AspNetCore.App" />` en el proyecto de pruebas, NuGet avisa que
`Microsoft.AspNetCore.WebUtilities` 2.3.10 tiene una vulnerabilidad moderada (NU1902). El Host no tiene ese aviso
porque ya trae esa referencia y usa la versión del framework. Con la línea en el proyecto de pruebas el aviso
desaparece. No se agrega ningún paquete.

## 4. Lote 2: los motivos de rechazo por el cliente real

### 4.1 La prueba modelo: `TestMatchHistoryClient`

La clase ya existe y ya usa el servicio falso. Cambian tres cosas:

1. La teoría deja de tener una fila `[InlineData]` escrita a mano por cada motivo. Usa `[MemberData]` con
   `EnumTheoryData.ListAllValues<MatchHistoryRejectionReason>()`, que arma una fila por cada valor de la enumeración.
   Sigue siendo un caso por valor, como pide la decisión de Angel, y si el contrato gana un valor nuevo aparece una
   fila nueva sin tocar la prueba.
2. Se agrega la prueba del valor desconocido (`(MatchHistoryRejectionReason)99`), también por el cliente.
3. Se borra `TestMatchHistoryContractTranslator`: sus dos pruebas repetían las del cliente, pero llamando directo al
   traductor.

La aserción compara nombres: `Assert.Equal(reason.ToString(), rejected?.Rejection.ToString())`. Funciona porque los
motivos del contrato y los del cliente se llaman igual. La excepción es `SearchRejectionReason.InvalidOptions`, que en
el cliente se llama `InvalidChoice`. Para esa enumeración la teoría lleva las parejas escritas a mano.

### 4.2 Cómo se comprobó

En la copia: compila sin avisos y pasan las 1,034 pruebas del cliente (había 1,036: se quitaron 3 casos repetidos y
se agregó 1).

| Cambio a propósito | Prueba que lo detectó |
|---|---|
| El contrato gana un valor `AddedLater` | la fila nueva `ThrowsSameRejection(reason: AddedLater)` |
| El traductor cruza los dos motivos | las dos filas de `ThrowsSameRejection` |
| El traductor pierde la guarda del valor desconocido | `…_UnknownRejectionReason_ThrowsArgumentOutOfRangeException` |

## 5. Elecciones mías que necesitan tu visto bueno

1. **Los nombres.** Usé `MockDatabase` porque así lo dijiste. En la clasificación de dobles de Meszaros (2007), una
   base en memoria que funciona de verdad es un *fake*, y un *mock* es un doble que revisa las llamadas que recibe. Si
   prefieres seguir la costumbre del proyecto (`Fake…`), sería `FakeDatabase`. Los repositorios se llaman `InMemory…`
   para que no se confundan con los `Fake…Repository` de `Bastion.Server.Application.Tests`.
2. **`DummyPort`** es temporal: cubre los puertos que todavía no tienen adaptador en memoria. Cada lote reemplaza los
   suyos, y cuando ya no quede ninguno se borra.
3. **La identidad por reflexión**, igual que EF Core. La otra opción es agregar al dominio un método para asignar el
   ID, pero eso cambia el código de producción solo para las pruebas.
4. **`FixedTimeProvider`** en lugar de mover `ManualTimeProvider` a un proyecto compartido. El Host solo pide la hora
   en estas pruebas y no usa temporizadores. Si el lote 6 necesita temporizadores, ahí se decide si se mueve.
5. **Los adaptadores de prueba viven en `Bastion.Server.Host.Tests/TestAdapters`**, no en un proyecto aparte, porque
   hoy solo los usa ese proyecto.

## 6. Qué escribirías, si apruebas

Lote 3:

1. Crear `tests/Bastion.Server.Host.Tests/Bastion.Server.Host.Tests.csproj` y agregar su línea en `Bastion.slnx`,
   debajo de `Bastion.Server.Application.Tests`.
2. Crear los diez archivos de `TestAdapters/`.
3. Crear `MatchHistory/TestMatchHistoryService.cs`.
4. `dotnet test tests/Bastion.Server.Host.Tests`: deben pasar 4 pruebas sin avisos.

Lote 2 (solo la prueba modelo):

1. Crear `tests/Bastion.Client.Tests/EnumTheoryData.cs`.
2. Cambiar `MatchHistory/TestMatchHistoryClient.cs` y borrar `MatchHistory/TestMatchHistoryContractTranslator.cs`.
3. `dotnet test tests/Bastion.Client.Tests`: deben pasar 1,034 pruebas sin avisos.

Son solo cambios de pruebas, así que no hace falta abrir el juego para probarlos.

## Referencias

Meszaros, G. (2007). *xUnit test patterns: Refactoring test code*. Addison-Wesley.

## Anexo A. Código del lote 3

### `tests/Bastion.Server.Host.Tests/Bastion.Server.Host.Tests.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">

    <ItemGroup>
        <FrameworkReference Include="Microsoft.AspNetCore.App" />
    </ItemGroup>

    <ItemGroup>
        <ProjectReference Include="..\..\src\Bastion.Server.Host\Bastion.Server.Host.csproj" />
    </ItemGroup>

</Project>
```

### Línea nueva en `Bastion.slnx`

```xml
        <Project Path="tests/Bastion.Server.Host.Tests/Bastion.Server.Host.Tests.csproj" />
```

### `tests/Bastion.Server.Host.Tests/TestAdapters/MockDatabase.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Reflection;
using Bastion.Domain.Accounts;
using Bastion.Domain.GameModes;
using Bastion.Domain.Matches;
using Bastion.Domain.Sessions;

namespace Bastion.Server.Host.Tests.TestAdapters;

public sealed class MockDatabase
{
    public const StringComparison TextComparison = StringComparison.OrdinalIgnoreCase;

    private const int FirstIdentityValue = 1;

    private readonly List<Account> _accounts = [];
    private readonly List<Session> _sessions = [];
    private readonly List<GameMode> _gameModes = [];
    private readonly List<Match> _matches = [];
    private int _nextAccountId = FirstIdentityValue;
    private int _nextSessionId = FirstIdentityValue;
    private int _nextMatchId = FirstIdentityValue;
    private int _nextGuestNumber = FirstIdentityValue;

    public bool IsUnreachable { get; set; }

    public IReadOnlyList<Account> Accounts => Read(_accounts);

    public IReadOnlyList<Session> Sessions => Read(_sessions);

    public IReadOnlyList<GameMode> GameModes => Read(_gameModes);

    public IReadOnlyList<Match> Matches => Read(_matches);

    public void InsertAccount(Account account)
    {
        EnsureReachable();
        AssignIdentity(account, nameof(Account.AccountId), _nextAccountId);
        _nextAccountId++;
        _accounts.Add(account);
    }

    public void InsertSession(Session session)
    {
        EnsureReachable();
        AssignIdentity(session, nameof(Session.SessionId), _nextSessionId);
        _nextSessionId++;
        _sessions.Add(session);
    }

    public void InsertGameMode(GameMode gameMode)
    {
        EnsureReachable();
        _gameModes.Add(gameMode);
    }

    public void InsertMatch(Match match)
    {
        EnsureReachable();
        AssignIdentity(match, nameof(Match.MatchId), _nextMatchId);
        _nextMatchId++;
        _matches.Add(match);
    }

    public int TakeNextGuestNumber()
    {
        EnsureReachable();
        int guestNumber = _nextGuestNumber;
        _nextGuestNumber++;
        return guestNumber;
    }

    public void EnsureReachable()
    {
        if (IsUnreachable)
        {
            throw new MockDatabaseException();
        }
    }

    private static void AssignIdentity<TRow>(TRow row, string identityPropertyName, int identityValue)
    {
        PropertyInfo identityProperty = typeof(TRow).GetProperty(identityPropertyName)
            ?? throw new MissingMemberException(typeof(TRow).Name, identityPropertyName);
        identityProperty.SetValue(row, identityValue);
    }

    private List<TRow> Read<TRow>(List<TRow> table)
    {
        EnsureReachable();
        return table;
    }
}
```
### `tests/Bastion.Server.Host.Tests/TestAdapters/MockDatabaseException.cs`

```csharp
using System.Data.Common;

namespace Bastion.Server.Host.Tests.TestAdapters;

public sealed class MockDatabaseException : DbException
{
    private const string UnreachableMessage = "The mock database is unreachable.";

    public MockDatabaseException()
        : base(UnreachableMessage)
    {
    }
}
```
### `tests/Bastion.Server.Host.Tests/TestAdapters/InMemoryUnitOfWork.cs`

```csharp
using System;
using Bastion.Server.Application.Accounts;
using Bastion.Server.Application.Auditing;
using Bastion.Server.Application.Common;
using Bastion.Server.Application.Friends;
using Bastion.Server.Application.GameModes;
using Bastion.Server.Application.Moderation;
using Bastion.Server.Application.PlayedMatches;
using Bastion.Server.Application.PrivateChat;
using Bastion.Server.Application.Profiles;
using Bastion.Server.Application.Ranking;
using Bastion.Server.Application.Sessions;

namespace Bastion.Server.Host.Tests.TestAdapters;

public sealed class InMemoryUnitOfWork : IUnitOfWork
{
    private readonly MockDatabase _database;

    public InMemoryUnitOfWork(MockDatabase database)
    {
        ArgumentNullException.ThrowIfNull(database);

        _database = database;
        Accounts = new InMemoryAccountRepository(database);
        Sessions = new InMemorySessionRepository(database);
        GameModes = new InMemoryGameModeRepository(database);
        PlayedMatches = new InMemoryPlayedMatchRepository(database);
        AccessLogs = DummyPort.Create<IAccessLogRepository>();
        Friendships = DummyPort.Create<IFriendshipRepository>();
        FriendRequests = DummyPort.Create<IFriendRequestRepository>();
        Sanctions = DummyPort.Create<ISanctionRepository>();
        Reports = DummyPort.Create<IReportRepository>();
        ModerationLogs = DummyPort.Create<IModerationLogRepository>();
        BannedWords = DummyPort.Create<IBannedWordRepository>();
        Messages = DummyPort.Create<IMessageRepository>();
        VerificationCodes = DummyPort.Create<IVerificationCodeRepository>();
        ModeStatistics = DummyPort.Create<IModeStatisticRepository>();
        SocialLinks = DummyPort.Create<ISocialLinkRepository>();
    }

    public IAccountRepository Accounts { get; }

    public ISessionRepository Sessions { get; }

    public IAccessLogRepository AccessLogs { get; }

    public IFriendshipRepository Friendships { get; }

    public IFriendRequestRepository FriendRequests { get; }

    public ISanctionRepository Sanctions { get; }

    public IReportRepository Reports { get; }

    public IModerationLogRepository ModerationLogs { get; }

    public IBannedWordRepository BannedWords { get; }

    public IMessageRepository Messages { get; }

    public IVerificationCodeRepository VerificationCodes { get; }

    public IGameModeRepository GameModes { get; }

    public IModeStatisticRepository ModeStatistics { get; }

    public ISocialLinkRepository SocialLinks { get; }

    public IPlayedMatchRepository PlayedMatches { get; }

    public void SaveChanges()
    {
        _database.EnsureReachable();
    }

    public void RunInTransaction(Action transactionalWork)
    {
        ArgumentNullException.ThrowIfNull(transactionalWork);

        _database.EnsureReachable();
        transactionalWork();
    }
}
```
### `tests/Bastion.Server.Host.Tests/TestAdapters/InMemoryAccountRepository.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using Bastion.Domain.Accounts;
using Bastion.Domain.Common;
using Bastion.Server.Application.Accounts;

namespace Bastion.Server.Host.Tests.TestAdapters;

public sealed class InMemoryAccountRepository : IAccountRepository
{
    private readonly MockDatabase _database;

    public InMemoryAccountRepository(MockDatabase database)
    {
        ArgumentNullException.ThrowIfNull(database);

        _database = database;
    }

    public Lookup<Account> FindByLoginIdentifier(string loginIdentifier)
    {
        ArgumentNullException.ThrowIfNull(loginIdentifier);

        Account? matchingAccount = _database.Accounts.FirstOrDefault(
            account => IsSameText(account.Nickname, loginIdentifier) || IsSameText(account.Email, loginIdentifier));
        return Lookup.FromNullable(matchingAccount, "Search=LoginIdentifier");
    }

    public Lookup<Account> FindById(int accountId)
    {
        Account? matchingAccount = _database.Accounts.FirstOrDefault(account => account.AccountId == accountId);
        return Lookup.FromNullable(matchingAccount, $"AccountId={accountId}");
    }

    public Lookup<Account> FindByNickname(string nickname)
    {
        ArgumentNullException.ThrowIfNull(nickname);

        Account? matchingAccount = _database.Accounts.FirstOrDefault(
            account => IsSameText(account.Nickname, nickname));
        return Lookup.FromNullable(matchingAccount, "Search=Nickname");
    }

    public Lookup<PlayerIdentity> FindPlayerIdentity(int accountId)
    {
        IEnumerable<Account> matchingAccounts = _database.Accounts
            .Where(account => account.AccountId == accountId);
        return FindIdentity(matchingAccounts, $"AccountId={accountId}");
    }

    public Lookup<PlayerIdentity> FindPlayerIdentityByFriendCode(string friendCode)
    {
        ArgumentNullException.ThrowIfNull(friendCode);

        IEnumerable<Account> playersWithCode = SelectActivePlayers()
            .Where(account => IsSameText(account.FriendCode, friendCode));
        return FindIdentity(playersWithCode, $"FriendCode={friendCode}");
    }

    public IReadOnlyList<PlayerIdentity> ListPlayerIdentities(IReadOnlyCollection<int> accountIds)
    {
        ArgumentNullException.ThrowIfNull(accountIds);

        IEnumerable<Account> requestedAccounts = _database.Accounts
            .Where(account => accountIds.Contains(account.AccountId));
        return ListIdentities(requestedAccounts);
    }

    public IReadOnlyList<PlayerIdentity> SearchPlayerIdentities(string nicknamePrefix, int limit)
    {
        ArgumentNullException.ThrowIfNull(nicknamePrefix);

        IEnumerable<Account> matchingPlayers = SelectActivePlayers()
            .Where(account => account.Nickname.StartsWith(nicknamePrefix, MockDatabase.TextComparison))
            .OrderBy(account => account.Nickname, StringComparer.OrdinalIgnoreCase)
            .Take(limit);
        return ListIdentities(matchingPlayers);
    }

    public bool IsNicknameTaken(string nickname)
    {
        ArgumentNullException.ThrowIfNull(nickname);

        return _database.Accounts.Any(account => IsSameText(account.Nickname, nickname));
    }

    public bool IsEmailTaken(string email)
    {
        ArgumentNullException.ThrowIfNull(email);

        return _database.Accounts.Any(account => IsSameText(account.Email, email));
    }

    public bool IsFriendCodeTaken(string friendCode)
    {
        ArgumentNullException.ThrowIfNull(friendCode);

        return _database.Accounts.Any(account => IsSameText(account.FriendCode, friendCode));
    }

    public int TakeNextGuestNumber()
    {
        return _database.TakeNextGuestNumber();
    }

    public void LockForUpdate(int accountId)
    {
        _ = _database.Accounts.Single(account => account.AccountId == accountId);
    }

    public void Add(Account account)
    {
        ArgumentNullException.ThrowIfNull(account);

        _database.InsertAccount(account);
    }

    private static bool IsSameText(string? storedText, string searchedText)
    {
        return string.Equals(storedText, searchedText, MockDatabase.TextComparison);
    }

    private static Lookup<PlayerIdentity> FindIdentity(IEnumerable<Account> accounts, string searchedKey)
    {
        Account? account = accounts.FirstOrDefault();
        if (account is null)
        {
            return Lookup.Missing<PlayerIdentity>(searchedKey);
        }

        var identity = PlayerIdentity.FromAccount(account);
        return Lookup.Found(identity);
    }

    private static List<PlayerIdentity> ListIdentities(IEnumerable<Account> accounts)
    {
        IEnumerable<PlayerIdentity> identities = accounts
            .Select(PlayerIdentity.FromAccount);
        return [.. identities];
    }

    private IEnumerable<Account> SelectActivePlayers()
    {
        IEnumerable<Account> activePlayers = _database.Accounts
            .Where(account => account.AccountType == AccountType.Registered)
            .Where(account => account.AccountStatus == AccountStatus.Active);
        return activePlayers;
    }
}
```
### `tests/Bastion.Server.Host.Tests/TestAdapters/InMemorySessionRepository.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using Bastion.Domain.Common;
using Bastion.Domain.Sessions;
using Bastion.Server.Application.Sessions;

namespace Bastion.Server.Host.Tests.TestAdapters;

public sealed class InMemorySessionRepository : ISessionRepository
{
    private readonly MockDatabase _database;

    public InMemorySessionRepository(MockDatabase database)
    {
        ArgumentNullException.ThrowIfNull(database);

        _database = database;
    }

    public void Add(Session session)
    {
        ArgumentNullException.ThrowIfNull(session);

        _database.InsertSession(session);
    }

    public Lookup<Session> FindByTokenHash(byte[] tokenHash)
    {
        ArgumentNullException.ThrowIfNull(tokenHash);

        Session? matchingSession = _database.Sessions.FirstOrDefault(
            session => session.TokenHash.SequenceEqual(tokenHash));
        return Lookup.FromNullable(matchingSession, "Search=TokenHash");
    }

    public IReadOnlyList<Session> ListOpen(int accountId)
    {
        IEnumerable<Session> openSessions = _database.Sessions
            .Where(session => session.AccountId == accountId && !session.EndedAt.HasValue);
        return [.. openSessions];
    }
}
```
### `tests/Bastion.Server.Host.Tests/TestAdapters/InMemoryGameModeRepository.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using Bastion.Domain.GameModes;
using Bastion.Server.Application.GameModes;

namespace Bastion.Server.Host.Tests.TestAdapters;

public sealed class InMemoryGameModeRepository : IGameModeRepository
{
    private readonly MockDatabase _database;

    public InMemoryGameModeRepository(MockDatabase database)
    {
        ArgumentNullException.ThrowIfNull(database);

        _database = database;
    }

    public IReadOnlyList<byte> ListActiveGameModeIds()
    {
        IEnumerable<byte> activeGameModeIds = SelectActiveGameModes()
            .Select(gameMode => gameMode.GameModeId);
        return [.. activeGameModeIds];
    }

    public IReadOnlyList<GameMode> ListActiveGameModes()
    {
        IEnumerable<GameMode> activeGameModes = SelectActiveGameModes();
        return [.. activeGameModes];
    }

    public IReadOnlyList<GameMode> ListGameModes()
    {
        IEnumerable<GameMode> gameModes = _database.GameModes
            .OrderBy(gameMode => gameMode.GameModeId);
        return [.. gameModes];
    }

    private IEnumerable<GameMode> SelectActiveGameModes()
    {
        IEnumerable<GameMode> activeGameModes = _database.GameModes
            .Where(gameMode => gameMode.IsActive)
            .OrderBy(gameMode => gameMode.GameModeId);
        return activeGameModes;
    }
}
```
### `tests/Bastion.Server.Host.Tests/TestAdapters/InMemoryPlayedMatchRepository.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using Bastion.Domain.Accounts;
using Bastion.Domain.Matches;
using Bastion.Server.Application.Accounts;
using Bastion.Server.Application.PlayedMatches;

namespace Bastion.Server.Host.Tests.TestAdapters;

public sealed class InMemoryPlayedMatchRepository : IPlayedMatchRepository
{
    private const int NoFilterValues = 0;

    private readonly MockDatabase _database;

    public InMemoryPlayedMatchRepository(MockDatabase database)
    {
        ArgumentNullException.ThrowIfNull(database);

        _database = database;
    }

    public int CountFinished(PlayedMatchFilter filter)
    {
        ArgumentNullException.ThrowIfNull(filter);

        IEnumerable<Match> finishedMatches = SelectFinishedMatches(filter);
        return finishedMatches.Count();
    }

    public IReadOnlyList<PlayedMatch> ListFinishedPage(PlayedMatchFilter filter, int skippedCount, int pageSize)
    {
        ArgumentNullException.ThrowIfNull(filter);

        IEnumerable<PlayedMatch> pageMatches = SelectFinishedMatches(filter)
            .OrderByDescending(match => match.EndedAt)
            .ThenByDescending(match => match.MatchId)
            .Skip(skippedCount)
            .Take(pageSize)
            .Select(match => ToPlayedMatch(match, filter.AccountId));
        return [.. pageMatches];
    }

    public IReadOnlyList<SharedMatch> ListSharedFinished(int firstAccountId, int secondAccountId)
    {
        IEnumerable<SharedMatch> sharedMatches = _database.Matches
            .Where(match => match.IsFinished())
            .Where(match => HasResult(match, firstAccountId) && HasResult(match, secondAccountId))
            .OrderByDescending(match => match.EndedAt)
            .ThenByDescending(match => match.MatchId)
            .Select(match => ToSharedMatch(match, firstAccountId, secondAccountId));
        return [.. sharedMatches];
    }

    private static bool HasResult(Match match, int accountId)
    {
        return match.Participations.Any(
            participation => participation.AccountId == accountId && participation.Result is not null);
    }

    private static SharedMatch ToSharedMatch(Match match, int firstAccountId, int secondAccountId)
    {
        MatchEndReason endReason = match.EndReason
            ?? throw new InvalidOperationException("A finished match has no end reason.");
        DateTime endedAt = match.EndedAt
            ?? throw new InvalidOperationException("A finished match has no end time.");
        HeadToHeadStanding firstStanding = ToStanding(match.GetParticipation(firstAccountId));
        HeadToHeadStanding secondStanding = ToStanding(match.GetParticipation(secondAccountId));
        var standings = new SharedStandings(firstStanding, secondStanding);
        return new SharedMatch(match.GameModeId, endReason, endedAt, standings);
    }

    private static HeadToHeadStanding ToStanding(Participation participation)
    {
        ParticipationResult result = participation.Result
            ?? throw new InvalidOperationException("A finished participation has no result.");
        return new HeadToHeadStanding(result, participation.Placement);
    }

    private IEnumerable<Match> SelectFinishedMatches(PlayedMatchFilter filter)
    {
        IEnumerable<Match> finishedMatches = _database.Matches
            .Where(match => match.IsFinished())
            .Where(match => HasResult(match, filter.AccountId));
        if (filter.GameModeIds.Count > NoFilterValues)
        {
            finishedMatches = finishedMatches.Where(match => filter.GameModeIds.Contains(match.GameModeId));
        }

        if (filter.EndReasons.Count > NoFilterValues)
        {
            finishedMatches = finishedMatches.Where(match => IsChosenEndReason(match, filter.EndReasons));
        }

        return finishedMatches;
    }

    private static bool IsChosenEndReason(Match match, IReadOnlyCollection<MatchEndReason> endReasons)
    {
        return match.EndReason is MatchEndReason endReason && endReasons.Contains(endReason);
    }

    private PlayedMatch ToPlayedMatch(Match match, int accountId)
    {
        Participation ownParticipation = match.GetParticipation(accountId);
        IEnumerable<PlayerIdentity> rivals = match.Participations
            .Where(participation => participation.AccountId != accountId)
            .OrderBy(participation => participation.TurnOrder)
            .Select(participation => FindAccount(participation.AccountId))
            .Select(PlayerIdentity.FromAccount);
        return new PlayedMatch(match, ownParticipation, [.. rivals]);
    }

    private Account FindAccount(int accountId)
    {
        return _database.Accounts.Single(account => account.AccountId == accountId);
    }
}
```
### `tests/Bastion.Server.Host.Tests/TestAdapters/FakeSessionTokenGenerator.cs`

```csharp
using System;
using System.Text;
using Bastion.Server.Application.Security;

namespace Bastion.Server.Host.Tests.TestAdapters;

public sealed class FakeSessionTokenGenerator : ISessionTokenGenerator
{
    public const string GeneratedToken = "generated-session-token";

    public GeneratedToken Generate()
    {
        byte[] tokenHash = Hash(GeneratedToken);
        return new GeneratedToken(GeneratedToken, tokenHash);
    }

    public byte[] Hash(string token)
    {
        ArgumentNullException.ThrowIfNull(token);

        return Encoding.UTF8.GetBytes(token);
    }
}
```
### `tests/Bastion.Server.Host.Tests/TestAdapters/DummyPort.cs`

```csharp
using System;
using System.Reflection;

namespace Bastion.Server.Host.Tests.TestAdapters;

public class DummyPort : DispatchProxy
{
    public static TPort Create<TPort>()
        where TPort : class
    {
        return Create<TPort, DummyPort>();
    }

    protected override object? Invoke(MethodInfo? targetMethod, object?[]? args)
    {
        string portName = targetMethod?.DeclaringType?.Name ?? nameof(DummyPort);
        string methodName = targetMethod?.Name ?? nameof(Invoke);
        throw new NotSupportedException($"{portName}.{methodName} has no test adapter yet.");
    }
}
```
### `tests/Bastion.Server.Host.Tests/TestAdapters/FixedTimeProvider.cs`

```csharp
using System;

namespace Bastion.Server.Host.Tests.TestAdapters;

public sealed class FixedTimeProvider : TimeProvider
{
    private readonly DateTimeOffset _utcNow;

    public FixedTimeProvider(DateTimeOffset utcNow)
    {
        _utcNow = utcNow;
    }

    public override DateTimeOffset GetUtcNow()
    {
        return _utcNow;
    }
}
```
### `tests/Bastion.Server.Host.Tests/TestAdapters/TestAdaptersRegistration.cs`

```csharp
using System;
using Bastion.Server.Application.Common;
using Bastion.Server.Application.Friends;
using Bastion.Server.Application.Matches;
using Bastion.Server.Application.Matchmaking;
using Bastion.Server.Application.Profiles;
using Bastion.Server.Application.Registrations;
using Bastion.Server.Application.Rooms;
using Bastion.Server.Application.Security;
using Microsoft.Extensions.DependencyInjection;

namespace Bastion.Server.Host.Tests.TestAdapters;

public static class TestAdaptersRegistration
{
    public static IServiceCollection AddBastionTestAdapters(this IServiceCollection services, MockDatabase database)
    {
        ArgumentNullException.ThrowIfNull(services);
        ArgumentNullException.ThrowIfNull(database);

        services.AddSingleton(database);
        services.AddScoped<IUnitOfWork, InMemoryUnitOfWork>();
        services.AddSingleton<ISessionTokenGenerator, FakeSessionTokenGenerator>();
        services.AddSingleton(DummyPort.Create<IMatchRepository>());
        services.AddSingleton(DummyPort.Create<IRoomRepository>());
        services.AddSingleton(DummyPort.Create<IRoomCodeGenerator>());
        services.AddSingleton(DummyPort.Create<ITurnOrderShuffler>());
        services.AddSingleton(DummyPort.Create<IPasswordHasher>());
        services.AddSingleton(DummyPort.Create<IFriendCodeGenerator>());
        services.AddSingleton(DummyPort.Create<ITwoFactorProvider>());
        services.AddSingleton(DummyPort.Create<IVerificationCodeGenerator>());
        services.AddSingleton(DummyPort.Create<IVerificationEmailSender>());
        services.AddSingleton(DummyPort.Create<IProfilePhotoFolder>());
        return services;
    }

    public static ServiceProvider BuildHost(MockDatabase database, TimeProvider clock)
    {
        ArgumentNullException.ThrowIfNull(clock);

        var services = new ServiceCollection();
        services.AddBastionTestAdapters(database);
        services.AddBastionApplication();
        services.AddBastionHost();
        services.AddSingleton(clock);
        return services.BuildServiceProvider();
    }
}
```
### `tests/Bastion.Server.Host.Tests/MatchHistory/TestMatchHistoryService.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using Bastion.Contracts.MatchHistory;
using Bastion.Contracts.Sessions;
using Bastion.Domain.Accounts;
using Bastion.Domain.GameModes;
using Bastion.Domain.Matches;
using Bastion.Domain.Sessions;
using Bastion.Server.Application.Security;
using Bastion.Server.Host.MatchHistory;
using Bastion.Server.Host.Tests.TestAdapters;
using CoreWCF;
using Microsoft.Extensions.DependencyInjection;
using Xunit;
using ContractEndReason = Bastion.Contracts.Matches.MatchEndReason;
using ContractResult = Bastion.Contracts.Matches.ParticipationResult;

namespace Bastion.Server.Host.Tests.MatchHistory;

public sealed class TestMatchHistoryService : IDisposable
{
    private const string PlayerToken = "luis-token";
    private const string GuestToken = "guest-token";
    private const string UnknownToken = "unknown-token";
    private const string PlayerNickname = "luis_quo";
    private const string PlayerEmail = "luis@bastion.test";
    private const string PlayerFriendCode = "LUQ8T2";
    private const string RivalNickname = "mar_rt";
    private const string RivalEmail = "mar@bastion.test";
    private const string RivalFriendCode = "MRT4KQ";
    private const string GuestFriendCode = "GST7Q2";
    private const int GuestNumber = 1;
    private const byte ClassicGameModeId = 1;
    private const byte BoardSize = 9;
    private const byte TwoPlayers = 2;
    private const byte WallsPerPlayer = 10;
    private const byte ClockMinutes = 5;
    private const short StartingElo = 1000;
    private const int FirstPageIndex = 0;
    private const string ClientIpAddress = "127.0.0.1";
    private const string DeviceFingerprint = "test-device";
    private const string ClientVersion = "1.0.0";

    private static readonly DateTime _registeredAt = new(2026, 10, 1, 12, 0, 0, DateTimeKind.Utc);
    private static readonly DateTime _startedAt = new(2026, 12, 7, 18, 0, 0, DateTimeKind.Utc);
    private static readonly DateTime _abandonedAt = new(2026, 12, 7, 18, 10, 0, DateTimeKind.Utc);
    private static readonly DateTime _now = new(2026, 12, 8, 18, 0, 0, DateTimeKind.Utc);
    private static readonly DateOnly _birthDate = new(2010, 6, 15);

    private static readonly MatchHistorySelection _firstPageOfAnyMatch = new()
    {
        GameMode = MatchHistoryModeFilter.Any,
        EndReason = MatchHistoryEndFilter.Any,
        PageIndex = FirstPageIndex,
    };

    private readonly MockDatabase _database = new();
    private readonly ServiceProvider _host;
    private readonly IMatchHistoryService _matchHistoryService;

    public TestMatchHistoryService()
    {
        var clock = new FixedTimeProvider(_now);
        _host = TestAdaptersRegistration.BuildHost(_database, clock);
        _matchHistoryService = _host.GetRequiredService<MatchHistoryService>();
        _database.InsertGameMode(CreateClassicGameMode());
    }

    public void Dispose()
    {
        _host.Dispose();
    }

    [Fact]
    public void ListMatchHistory_RivalAbandoned_ReturnsWonMatchAgainstRival()
    {
        Account player = AddRegisteredAccount(PlayerNickname, PlayerEmail, PlayerFriendCode);
        Account rival = AddRegisteredAccount(RivalNickname, RivalEmail, RivalFriendCode);
        OpenSession(player, PlayerToken);
        AddMatchAbandonedBy(rival, player);
        (ContractResult, ContractEndReason, string)[] expectedEntries =
        [
            (ContractResult.Won, ContractEndReason.Abandonment, RivalNickname),
        ];

        MatchHistoryPage page = _matchHistoryService.ListMatchHistory(PlayerToken, _firstPageOfAnyMatch);

        Assert.Equal(expectedEntries, SummarizeEntries(page));
    }

    [Fact]
    public void ListMatchHistory_UnknownToken_ThrowsInvalidSessionFault()
    {
        Action listMatchHistory = () => _matchHistoryService.ListMatchHistory(UnknownToken, _firstPageOfAnyMatch);

        Assert.Throws<FaultException<InvalidSessionFault>>(listMatchHistory);
    }

    [Fact]
    public void ListMatchHistory_GuestSession_ThrowsMatchHistoryRejectedFault()
    {
        var guest = Account.CreateGuest(GuestNumber, GuestFriendCode, _registeredAt);
        _database.InsertAccount(guest);
        OpenSession(guest, GuestToken);

        Action listMatchHistory = () => _matchHistoryService.ListMatchHistory(GuestToken, _firstPageOfAnyMatch);

        Assert.Throws<FaultException<MatchHistoryRejectedFault>>(listMatchHistory);
    }

    [Fact]
    public void ListMatchHistory_UnreachableDatabase_ThrowsServerFault()
    {
        _database.IsUnreachable = true;

        Action listMatchHistory = () => _matchHistoryService.ListMatchHistory(PlayerToken, _firstPageOfAnyMatch);

        Assert.Throws<FaultException>(listMatchHistory);
    }

    private static GameMode CreateClassicGameMode()
    {
        return new GameMode
        {
            GameModeId = ClassicGameModeId,
            Code = GameModeCode.Classic,
            BoardSize = BoardSize,
            PlayerCount = TwoPlayers,
            WallsPerPlayer = WallsPerPlayer,
            IsActive = true,
        };
    }

    private static List<(ContractResult, ContractEndReason, string)> SummarizeEntries(MatchHistoryPage page)
    {
        MatchHistoryEntry[] entries = page.Entries ?? [];
        IEnumerable<(ContractResult, ContractEndReason, string)> summaries = entries
            .Select(entry => (entry.Result, entry.EndReason, DescribeRivals(entry)));
        return [.. summaries];
    }

    private static string DescribeRivals(MatchHistoryEntry entry)
    {
        MatchHistoryRival[] rivals = entry.Rivals ?? [];
        IEnumerable<string> nicknames = rivals.Select(rival => rival.Nickname ?? string.Empty);
        return string.Join(", ", nicknames);
    }

    private Account AddRegisteredAccount(string nickname, string email, string friendCode)
    {
        var registration = new NewPlayerAccount
        {
            Nickname = nickname,
            Email = email,
            BirthDate = _birthDate,
            PreferredLanguage = AccountPolicy.SpanishLanguageCode,
            FriendCode = friendCode,
            Terms = new TermsAcceptance(TermsOfUse.CurrentVersion, AccountPolicy.SpanishLanguageCode),
        };
        var account = new Account(registration, _registeredAt);
        _database.InsertAccount(account);
        return account;
    }

    private void OpenSession(Account account, string token)
    {
        ISessionTokenGenerator tokenGenerator = _host.GetRequiredService<ISessionTokenGenerator>();
        byte[] tokenHash = tokenGenerator.Hash(token);
        var connection = new ClientConnection(ClientIpAddress, DeviceFingerprint, ClientVersion);
        var session = new Session(account.AccountId, tokenHash, _now, connection);
        _database.InsertSession(session);
    }

    private void AddMatchAbandonedBy(Account abandoningPlayer, Account remainingPlayer)
    {
        GameMode classic = _database.GameModes.Single(gameMode => gameMode.Code == GameModeCode.Classic);
        var format = new MatchFormat(classic, ClockMinutes);
        MatchEntrant[] entrants =
        [
            new(remainingPlayer.AccountId, StartingElo),
            new(abandoningPlayer.AccountId, StartingElo),
        ];
        var match = Match.StartPrivate(format, entrants, _startedAt);
        match.Abandon(abandoningPlayer.AccountId, _abandonedAt);
        _database.InsertMatch(match);
    }
}
```

## Anexo B. Código del lote 2 (prueba modelo)

### `tests/Bastion.Client.Tests/EnumTheoryData.cs`

```csharp
using System;
using Xunit;

namespace Bastion.Client.Tests;

public static class EnumTheoryData
{
    public static TheoryData<TEnum> ListAllValues<TEnum>()
        where TEnum : struct, Enum
    {
        TEnum[] values = Enum.GetValues<TEnum>();
        return [.. values];
    }
}
```
### `tests/Bastion.Client.Tests/MatchHistory/TestMatchHistoryClient.cs`

```csharp
using System;
using System.ServiceModel;
using Bastion.Client.Networking.Channels;
using Bastion.Client.Networking.MatchHistory;
using Bastion.Client.Tests.Fakes;
using Bastion.Contracts.MatchHistory;
using Xunit;

namespace Bastion.Client.Tests.MatchHistory;

public sealed class TestMatchHistoryClient
{
    private const string SessionToken = "session-token";
    private const int FirstPageIndex = 0;
    private const MatchHistoryRejectionReason UnknownReason = (MatchHistoryRejectionReason)99;

    private static readonly MatchHistoryQuery _firstPageQuery = new(
        HistoryModeFilter.Any,
        HistoryEndFilter.Any,
        FirstPageIndex);

    private readonly FakeMatchHistoryService _service = new();
    private readonly MatchHistoryClient _matchHistoryClient;

    public TestMatchHistoryClient()
    {
        var channel = new FakeServiceChannel<IMatchHistoryService>(_service);
        _matchHistoryClient = new MatchHistoryClient(channel);
    }

    public static TheoryData<MatchHistoryRejectionReason> RejectionReasons =>
        EnumTheoryData.ListAllValues<MatchHistoryRejectionReason>();

    [Theory]
    [MemberData(nameof(RejectionReasons))]
    public void ListMatchHistory_RejectedFault_ThrowsSameRejection(MatchHistoryRejectionReason reason)
    {
        var fault = new MatchHistoryRejectedFault { Reason = reason };
        _service.Failure = new FaultException<MatchHistoryRejectedFault>(fault);
        Action listMatchHistory = () => _matchHistoryClient.ListMatchHistory(SessionToken, _firstPageQuery);

        Exception? exception = Record.Exception(listMatchHistory);

        var rejected = exception as MatchHistoryRejectedException;
        Assert.Equal(reason.ToString(), rejected?.Rejection.ToString());
    }

    [Fact]
    public void ListMatchHistory_UnknownRejectionReason_ThrowsArgumentOutOfRangeException()
    {
        var fault = new MatchHistoryRejectedFault { Reason = UnknownReason };
        _service.Failure = new FaultException<MatchHistoryRejectedFault>(fault);

        Action listMatchHistory = () => _matchHistoryClient.ListMatchHistory(SessionToken, _firstPageQuery);

        Assert.Throws<ArgumentOutOfRangeException>(listMatchHistory);
    }

    [Fact]
    public void ListMatchHistory_UntypedFault_ThrowsServerErrorException()
    {
        _service.Failure = new FaultException();

        Action listMatchHistory = () => _matchHistoryClient.ListMatchHistory(SessionToken, _firstPageQuery);

        Assert.Throws<ServerErrorException>(listMatchHistory);
    }
}
```
