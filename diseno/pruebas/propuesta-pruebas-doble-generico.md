---
tipo: referencia
verificado: 2026-12-08 (prototipos compilados y probados en copias de main 5ce53f0 y de la rama communication-tests; nada escrito en el repositorio; reemplazada ese mismo día)
---
# Propuesta de pruebas de comunicación con doble genérico (reemplazada)

Estado: reemplazada el 2026-12-08 por [[propuesta-pruebas-adaptadores]] (ver [[D-157j-las-pruebas-entran-por-el-contrato|D-157j]]). José pidió guardarla completa. Lo que sigue vigente de ella está en [[D-156j-las-pruebas-de-comunicacion-se-proponen|D-156j]]: el trabajo por lotes, un proyecto de pruebas por hexágono y el lote 1.

Tiene tres partes:

1. el plan de lotes y las decisiones de estructura, como se entregaron con el lote 1;
2. el doble genérico `FakePortDispatchProxy<TPort>` y su prueba modelo en el Host;
3. el lote 2 de entonces (motivos de rechazo con `EnumTranslation`), que se construyó y se probó, pero no se llegó a entregar.

## 1. Plan de lotes y decisiones de estructura

Cada lote agrupa pruebas con **la misma estructura**: primero va **una prueba modelo** explicada completa, y las
demás del lote siguen ese mismo molde. Se entrega un lote a la vez; el siguiente empieza cuando apruebes el anterior.

| Lote | Grupo (estructura de la prueba modelo) | Proyecto | Casos aprox. |
|---|---|---|---|
| **1** | **Convenciones de los contratos, revisadas por reflexión** | **`Bastion.Contracts.Tests` (nuevo)** | **4** |
| 2 | Motivos de rechazo en el cliente: una prueba por enumeración que recorre todos sus valores | `Bastion.Client.Tests` | 34 |
| 3 | Fallas del servidor: una teoría por servicio, con una fila por cada `catch`. Aquí entran el doble genérico y `Bastion.TestDoubles` | `Bastion.Server.Host.Tests` (nuevo) | 117 |
| 4 | Guardas del servidor y operaciones de un solo sentido | `Bastion.Server.Host.Tests` | 45 |
| 5 | Flujos normales del servidor, uno por operación | `Bastion.Server.Host.Tests` | 58 |
| 6 | Motivos de rechazo en el servidor y registro de canales de notificación | `Bastion.Server.Host.Tests` | 23 |
| 7 | Fallas del cliente: una teoría por cliente de red, con las fallas tipadas y las de transporte | `Bastion.Client.Tests` | 60 |
| 8 | Flujos normales de los 9 clientes de red que hoy no tienen pruebas | `Bastion.Client.Tests` | 46 |
| 9 | Notificaciones que reparte el cliente | `Bastion.Client.Tests` | 24 |
| 10 | Valores límite y limpieza de pruebas repetidas | los dos | 15 |

Son unos 426 casos en unos 280 métodos de prueba. Las cifras de los lotes 2 a 10 son estimaciones hechas a partir del
código, no pruebas ya escritas.

Decisiones de estructura que ya quedaron tomadas:

- **Un proyecto de pruebas por hexágono.** Los contratos, el servidor y el cliente se prueban cada uno en su
  proyecto, y ninguno mezcla cliente con servidor. Cuando una prueba falla se sabe de qué lado está el error.
- **Las 30 pruebas que ya existen para los clientes de red se quedan como están.**
- **Un solo doble genérico para las interfaces.** En lugar de escribir una clase de doble por cada interfaz de la
  aplicación (28) o de los contratos (16), se usa `FakePortDispatchProxy<TPort>`:
  - se configura escribiendo la llamada a la interfaz, así que el compilador avisa si la interfaz cambia;
  - guarda cada llamada con sus argumentos, para revisarlos con su tipo.

  Vive en un proyecto pequeño, `tests/Bastion.TestDoubles`, que no depende de nada de Bastión. Lo usan los proyectos
  de pruebas del servidor y del cliente. Llega en el lote 3, junto con `ManualTimeProvider`, que se mueve ahí desde
  `Bastion.Client.Tests`.

## 2. El doble genérico

### 2.1 Cómo funciona

- `FakePortDispatchProxy<TPort>` hereda de `DispatchProxy`. .NET crea al correr una clase que implementa la interfaz `TPort` y manda cada llamada al método `Invoke` del doble.
- **Respuestas.** `AnswerEveryCall(port => port.StartMatch(token, default), 7)` configura la respuesta escribiendo la llamada, así el compilador revisa el nombre del método y sus tipos. La respuesta se guarda por método.
- **Fallas.** `FailWith(excepción)` hace que cualquier llamada lance esa excepción. Así se probaban los `catch` del Host.
- **Llamadas recibidas.** `Calls` guarda cada llamada como texto, con sus argumentos en cultura invariante. `DescribeCall(port => port.LeaveRoom(token, hora))` arma el texto esperado, y la prueba compara las dos listas.
- Un método `void` devuelve `Missing.Value`. Un método sin respuesta configurada lanza `InvalidOperationException`.
- Vivía en `tests/Bastion.TestDoubles`, una biblioteca sin referencias a Bastión. Su `.csproj` anula lo que pone `tests/Directory.Build.props`: `OutputType` Library, `IsTestProject` false y quita los tres paquetes de prueba. Ahí también se iba a mover `ManualTimeProvider` desde `Bastion.Client.Tests`.
- En el Host, la prueba armaba un contenedor con el doble registrado como `IPrivateRoomService` y creaba `RoomService` con ese contenedor. La aplicación real no corría.

### 2.2 Cómo se comprobó

- Compilaba sin avisos y pasaban 4 pruebas de contratos y 13 del Host. De 8 cambios hechos a propósito, cada uno lo detectó una prueba.
- Con la versión final del doble, dos cambios en los argumentos (token vacío y hora equivocada) fallaban una prueba cada uno, y cambiar un parámetro de la interfaz rompía la compilación de la prueba (CS1503: el argumento no es del tipo que pide el método).
- Límite: comparar argumentos como texto es débil para `RegistrationForm` (una clase sin `ToString` propio) y para `byte[]`, entre los 20 tipos de argumento de los puertos.

### 2.3 Alternativa que también se construyó: self-shunt

La clase de prueba implementa la interfaz ella misma, repartida en clases parciales (`RoomsShunt/`). Daba las mismas 13 pruebas y detectaba los mismos 4 cambios. Se descartó porque pedía escribir a mano unos 140 miembros: 75 de los puertos de la aplicación y 65 de los contratos.

### 2.4 Código del prototipo

#### `tests/Bastion.TestDoubles/Bastion.TestDoubles.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">

    <PropertyGroup>
        <OutputType>Library</OutputType>
        <IsTestProject>false</IsTestProject>
    </PropertyGroup>

    <ItemGroup>
        <PackageReference Remove="Microsoft.NET.Test.Sdk" />
        <PackageReference Remove="xunit.v3" />
        <PackageReference Remove="xunit.runner.visualstudio" />
    </ItemGroup>

</Project>
```

#### `tests/Bastion.TestDoubles/FakePortDispatchProxy.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.Linq;
using System.Linq.Expressions;
using System.Reflection;

namespace Bastion.TestDoubles;

public class FakePortDispatchProxy<TPort> : DispatchProxy
    where TPort : class
{
    private readonly Dictionary<MethodInfo, object> _answers = [];
    private readonly List<string> _calls = [];
    private Exception? _failure;

    public IReadOnlyList<string> Calls
    {
        get
        {
            return _calls;
        }
    }

    public static FakePortDispatchProxy<TPort> CreateFake()
    {
        TPort port = Create<TPort, FakePortDispatchProxy<TPort>>();
        var fake = (FakePortDispatchProxy<TPort>)(object)port;
        return fake;
    }

    public TPort AsPort()
    {
        var port = (TPort)(object)this;
        return port;
    }

    public void AnswerEveryCall<TResult>(Expression<Func<TPort, TResult>> call, TResult result)
        where TResult : notnull
    {
        ArgumentNullException.ThrowIfNull(call);

        MethodCallExpression methodCall = RequireMethodCall(call.Body);
        _answers[methodCall.Method] = result;
    }

    public void FailWith(Exception failure)
    {
        ArgumentNullException.ThrowIfNull(failure);

        _failure = failure;
    }

    public string DescribeCall(Expression<Action<TPort>> call)
    {
        ArgumentNullException.ThrowIfNull(call);

        MethodCallExpression methodCall = RequireMethodCall(call.Body);
        IEnumerable<string> arguments = methodCall.Arguments.Select(ReadArgument);
        string description = Describe(methodCall.Method, arguments);
        return description;
    }

    protected override object Invoke(MethodInfo? targetMethod, object?[]? args)
    {
        ArgumentNullException.ThrowIfNull(targetMethod);

        object?[] receivedArguments = args ?? [];
        IEnumerable<string> arguments = receivedArguments.Select(FormatValue);
        _calls.Add(Describe(targetMethod, arguments));
        ThrowFailure();
        return FindAnswer(targetMethod);
    }

    private static MethodCallExpression RequireMethodCall(Expression body)
    {
        if (body is not MethodCallExpression methodCall)
        {
            throw new ArgumentException("The expression must call one method of the port.", nameof(body));
        }

        return methodCall;
    }

    private static string ReadArgument(Expression argument)
    {
        UnaryExpression boxedArgument = Expression.Convert(argument, typeof(object));
        Func<object?> readValue = Expression.Lambda<Func<object?>>(boxedArgument).Compile();
        string value = FormatValue(readValue());
        return value;
    }

    private static string FormatValue(object? value)
    {
        string text = Convert.ToString(value, CultureInfo.InvariantCulture) ?? string.Empty;
        return text;
    }

    private static string Describe(MethodInfo method, IEnumerable<string> arguments)
    {
        string description = $"{method.Name}({string.Join(", ", arguments)})";
        return description;
    }

    private void ThrowFailure()
    {
        if (_failure is not null)
        {
            throw _failure;
        }
    }

    private object FindAnswer(MethodInfo method)
    {
        if (method.ReturnType == typeof(void))
        {
            return Missing.Value;
        }

        if (!_answers.TryGetValue(method, out object? answer))
        {
            throw new InvalidOperationException($"The fake {typeof(TPort).Name} has no answer for {method.Name}.");
        }

        return answer;
    }
}
```

#### `tests/Bastion.Server.Host.Tests/Bastion.Server.Host.Tests.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">

    <ItemGroup>
        <FrameworkReference Include="Microsoft.AspNetCore.App" />
    </ItemGroup>

    <ItemGroup>
        <ProjectReference Include="..\..\src\Bastion.Server.Host\Bastion.Server.Host.csproj" />
        <ProjectReference Include="..\Bastion.TestDoubles\Bastion.TestDoubles.csproj" />
    </ItemGroup>

</Project>
```

#### `tests/Bastion.Server.Host.Tests/Fakes/FakeDbException.cs`

```csharp
using System.Data.Common;

namespace Bastion.Server.Host.Tests.Fakes;

public sealed class FakeDbException : DbException
{
    public FakeDbException()
        : base("The fake database command failed.")
    {
    }
}
```

#### `tests/Bastion.Server.Host.Tests/Rooms/TestRoomService.cs`

```csharp
using System;
using Bastion.Contracts.Rooms;
using Bastion.Contracts.Sessions;
using Bastion.Domain.Common;
using Bastion.Server.Application.Matches;
using Bastion.Server.Application.Rooms;
using Bastion.Server.Application.Sessions;
using Bastion.Server.Host.Rooms;
using Bastion.Server.Host.Tests.Fakes;
using Bastion.TestDoubles;
using CoreWCF;
using Microsoft.Extensions.DependencyInjection;
using Xunit;

namespace Bastion.Server.Host.Tests.Rooms;

public sealed class TestRoomService
{
    private const string SessionToken = "session-token";
    private const string RoomCode = "ABC123";
    private const int StartedMatchId = 7;

    private static readonly DateTimeOffset _clockTime = new(2026, 12, 8, 12, 0, 0, TimeSpan.Zero);

    private readonly FakePortDispatchProxy<IPrivateRoomService> _privateRoomService = FakePortDispatchProxy<IPrivateRoomService>.CreateFake();
    private readonly RoomService _roomService;

    public TestRoomService()
    {
        ServiceProvider services = new ServiceCollection()
            .AddScoped(_ => _privateRoomService.AsPort())
            .BuildServiceProvider();
        IServiceScopeFactory scopeFactory = services.GetRequiredService<IServiceScopeFactory>();
        _roomService = new RoomService(scopeFactory, new ManualTimeProvider(_clockTime));
    }

    public static TheoryData<Exception, Type> ApplicationFailures
    {
        get
        {
            var failures = new TheoryData<Exception, Type>
            {
                { new InvalidSessionException(), typeof(FaultException<InvalidSessionFault>) },
                { new GuestAccountException(), typeof(FaultException<RoomRejectedFault>) },
                { new RoomRejectedException(RoomRejection.RoomFull), typeof(FaultException<RoomRejectedFault>) },
                { new RoomCodeUnavailableException(), typeof(FaultException) },
                { new RoomRepositoryException(), typeof(FaultException) },
                { new MatchRepositoryException(), typeof(FaultException) },
                { new FakeDbException(), typeof(FaultException) },
            };
            return failures;
        }
    }

    [Fact]
    public void JoinRoom_NullSession_ThrowsInvalidSessionFault()
    {
        Action joinRoom = () => _roomService.JoinRoom(null, RoomCode);

        Exception? exception = Record.Exception(joinRoom);

        Assert.IsType<FaultException<InvalidSessionFault>>(exception);
    }

    [Theory]
    [MemberData(nameof(ApplicationFailures))]
    public void JoinRoom_ApplicationFailure_ThrowsItsFault(Exception failure, Type expectedFault)
    {
        _privateRoomService.FailWith(failure);
        Action joinRoom = () => _roomService.JoinRoom(SessionToken, RoomCode);

        Exception? exception = Record.Exception(joinRoom);

        Assert.IsType(expectedFault, exception);
    }

    [Fact]
    public void StartMatch_ReadyRoom_StartsTheMatch()
    {
        _privateRoomService.AnswerEveryCall(port => port.StartMatch(SessionToken, default), StartedMatchId);
        string[] expectedCalls = [_privateRoomService.DescribeCall(port => port.StartMatch(SessionToken, _clockTime.UtcDateTime))];

        _roomService.StartMatch(SessionToken);

        Assert.Equal(expectedCalls, _privateRoomService.Calls);
    }

    [Fact]
    public void FindOwnRoom_NoRoom_ReportsOutsideRoom()
    {
        var missingRoom = Lookup.Missing<RoomSnapshot>(SessionToken);
        _privateRoomService.AnswerEveryCall(port => port.FindOwnRoom(SessionToken, default), missingRoom);

        OwnRoomResult result = _roomService.FindOwnRoom(SessionToken);

        Assert.False(result.IsInRoom);
    }

    [Fact]
    public void LeaveRoom_OpenSession_LeavesTheRoom()
    {
        string[] expectedCalls = [_privateRoomService.DescribeCall(port => port.LeaveRoom(SessionToken, _clockTime.UtcDateTime))];

        _roomService.LeaveRoom(SessionToken);

        Assert.Equal(expectedCalls, _privateRoomService.Calls);
    }

    [Fact]
    public void LeaveRoom_NullSession_SkipsTheApplication()
    {
        _roomService.LeaveRoom(null);

        Assert.Empty(_privateRoomService.Calls);
    }

    [Fact]
    public void LeaveRoom_DatabaseFailure_DoesNotThrow()
    {
        _privateRoomService.FailWith(new FakeDbException());
        Action leaveRoom = () => _roomService.LeaveRoom(SessionToken);

        Exception? exception = Record.Exception(leaveRoom);

        Assert.Null(exception);
    }
}
```

#### `tests/Bastion.Client.Tests/Rooms/TestRoomClient.cs`

```csharp
using System;
using System.ServiceModel;
using Bastion.Client.Networking.Channels;
using Bastion.Client.Networking.Rooms;
using Bastion.Client.Networking.Sessions;
using Bastion.Client.Tests.Fakes;
using Bastion.Contracts.Rooms;
using Bastion.Contracts.Sessions;
using Bastion.TestDoubles;
using Xunit;

namespace Bastion.Client.Tests.Rooms;

public sealed class TestRoomClient
{
    private const string SessionToken = "session-token";
    private const string RoomCode = "ABC123";

    private readonly FakePortDispatchProxy<IRoomService> _roomService = FakePortDispatchProxy<IRoomService>.CreateFake();
    private readonly RoomClient _roomClient;

    public TestRoomClient()
    {
        var channel = new FakeServiceChannel<IRoomService>(_roomService.AsPort());
        _roomClient = new RoomClient(channel, new FakeNotificationClient());
    }

    public static TheoryData<Exception, Type> ServiceFailures
    {
        get
        {
            var roomFull = new RoomRejectedFault { Reason = RoomRejectionReason.RoomFull };
            var failures = new TheoryData<Exception, Type>
            {
                { new FaultException<RoomRejectedFault>(roomFull), typeof(RoomRejectedException) },
                { new FaultException<InvalidSessionFault>(new InvalidSessionFault()), typeof(InvalidSessionException) },
                { new FaultException(), typeof(ServerErrorException) },
                { new EndpointNotFoundException("The server is not listening."), typeof(ServerUnreachableException) },
                { new CommunicationException(), typeof(ConnectionLostException) },
                { new TimeoutException(), typeof(ConnectionLostException) },
            };
            return failures;
        }
    }

    [Theory]
    [MemberData(nameof(ServiceFailures))]
    public void JoinRoom_ServiceFailure_ThrowsClientException(Exception failure, Type expectedException)
    {
        _roomService.FailWith(failure);
        Action joinRoom = () => _roomClient.JoinRoom(SessionToken, RoomCode);

        Exception? exception = Record.Exception(joinRoom);

        Assert.IsType(expectedException, exception);
    }
}
```

## 3. El lote 2 de entonces: motivos de rechazo con `EnumTranslation`

Se reemplazó por el lote 2 de [[propuesta-pruebas-adaptadores]], que pasa por el cliente de red real y arma una fila por cada valor, como pide [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]].

Fecha: 8 de diciembre de 2026. Base: la rama `communication-tests`, que ya tiene guardado el lote 1. Las pruebas de
interfaz gráfica siguen fuera de la propuesta. Todo se probó en una copia del repositorio; tú escribes los archivos.

### 1. Qué cubre el lote 2

Cuando el servidor rechaza algo (la sala está llena, el código ya se usó, la contraseña nueva es igual a la anterior),
manda una falla con un **motivo**: un valor de una enumeración del contrato, como `RoomRejectionReason.RoomFull`. El
cliente de red traduce ese valor a su propia enumeración (`RoomRejection.RoomFull`) y la pantalla elige el mensaje con
ella. Hay 17 enumeraciones de motivos con 94 valores en total.

Cada traducción puede fallar de dos formas:

| Error | Qué ve el jugador | Prueba |
|---|---|---|
| Un valor se traduce a otro, o falta en el diccionario | el mensaje de otro rechazo, o un error en lugar del mensaje | `…_AnyReason_KeepsItsName` (modelo) |
| Llega un valor que el cliente no conoce (un servidor más nuevo) y el cliente inventa un rechazo | un mensaje equivocado en silencio | `…_UnknownReason_ThrowsArgumentOutOfRangeException` |

En términos de particiones, cada enumeración tiene dos clases de entrada: **valor conocido** y **valor desconocido**.
De la primera se prueban todos los valores en una sola prueba, porque cada valor es una entrada distinta de un
diccionario o un brazo distinto de un `switch`: un error en uno no se ve probando otro. De la segunda basta un
representante, porque cualquier valor fuera de la enumeración sigue el mismo camino. Son 17 × 2 = 34 casos.

Las 17 enumeraciones y por dónde las prueba cada una:

| Enumeración del contrato | Valores | Se traduce a | Cómo llega la prueba |
|---|---|---|---|
| `RoomRejectionReason` | 16 | `RoomRejection` | `RoomContractTranslator.ToRejection` (modelo) |
| `RoomInvitationRejectionReason` | 8 | `InvitationRejection` | `RoomInvitationContractTranslator.ToRejection` |
| `ChatRejectionReason` | 6 | `ChatRejection` | `ChatContractTranslator.ToRejection` |
| `FriendshipRejectionReason` | 9 | `FriendshipRejection` | `FriendContractTranslator.ToRejection` |
| `LeaderboardRejectionReason` | 3 | `RankingRejection` | `LeaderboardContractTranslator.ToRejection` |
| `MatchHistoryRejectionReason` | 2 | `MatchHistoryRejection` | `MatchHistoryContractTranslator.ToRejection` |
| `ReportRejectionReason` | 6 | `ReportRejection` | `ReportContractTranslator.ToRejection` |
| `EmailVerificationRejectionReason` | 2 | `EmailVerificationRejection` | `RegistrationContractTranslator.ToEmailVerificationRejection` |
| `RegistrationRejectionReason` | 5 | `RegistrationProblem` | dentro de la falla, con `RegistrationContractTranslator.ToRejection` |
| `WallRejectionReason` | 4 | `WallPlacementRejection` | dentro de la falla, con `MatchContractTranslator.ToIllegalWallException` |
| `DrawOfferRejectionReason` | 3 | `DrawOfferRefusal` | dentro de la falla, con `MatchContractTranslator.ToDrawOfferRejectedException` |
| `RestrictionReason` | 4 | `AccountRestriction` | dentro de la falla, con `AccountContractTranslator.ToServiceCallException` |
| `TwoFactorRejectionReason` | 7 | `TwoFactorRejection` | igual |
| `LoginCodeRejectionReason` | 3 | `LoginCodeRejection` | igual |
| `PasswordChangeRejectionReason` | 4 | `PasswordChangeRejection` | igual |
| `ProfileRejectionReason` | 7 | `ProfileRejection` | dentro de la falla, con `ProfileContractTranslator.ToServiceCallException` |
| `SearchRejectionReason` | 5 | `SearchRejection` | por `MatchmakingClient.StartSearch`, porque la traducción es privada del cliente |

### 2. Lo que tienes que crear y cambiar

Todo va en `tests/Bastion.Client.Tests`, que ya referencia `Bastion.Client.Networking` y `Bastion.Contracts`. No hay
proyectos nuevos, ni paquetes, ni cambios en `Bastion.slnx`.

Archivos nuevos:

```
tests/Bastion.Client.Tests/
├── EnumTranslation.cs
├── Matches/TestMatchContractTranslator.cs
├── Profiles/TestProfileContractTranslator.cs
├── Reports/TestReportContractTranslator.cs
└── Rooms/TestRoomInvitationContractTranslator.cs
```

Archivos que cambian:

| Clase | Agrega | Quita |
|---|---|---|
| `Rooms/TestRoomContractTranslator` | recorrido + desconocido | 2 pruebas de un solo motivo |
| `Chat/TestChatContractTranslator` | recorrido + desconocido | la teoría de 4 filas |
| `Friends/TestFriendContractTranslator` | recorrido | la teoría de 9 filas y 2 pruebas de un solo motivo |
| `Ranking/TestLeaderboardContractTranslator` | recorrido | la teoría de 3 filas |
| `MatchHistory/TestMatchHistoryContractTranslator` | recorrido | la teoría de 2 filas |
| `Registrations/TestRegistrationContractTranslator` | 2 recorridos + 2 desconocidos | 1 prueba de un solo motivo |
| `Accounts/TestAccountContractTranslator` | 4 recorridos + 2 desconocidos | las teorías de 7 y 3 filas |
| `Matchmaking/TestMatchmakingClient` | teoría de 5 filas + desconocido | 2 pruebas de un solo motivo |

Las 5 pruebas de motivo desconocido que ya existían (amistad, clasificación, historial, segundo factor y código de
inicio de sesión) ya seguían este molde y se quedan como están.

Para correrlas:

```powershell
dotnet test tests/Bastion.Client.Tests
```

### 3. La prueba modelo

```csharp
    [Fact]
    public void ToRejection_AnyReason_KeepsItsName()
    {
        string[] reasonNames = Enum.GetNames<RoomRejectionReason>();

        IReadOnlyList<string> rejectionNames = EnumTranslation.ListTranslatedNames<RoomRejectionReason, RoomRejection>(
            RoomContractTranslator.ToRejection);

        Assert.Equal(reasonNames, rejectionNames);
    }
```

Y el método que usa, en una clase nueva de la raíz del proyecto:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Bastion.Client.Tests;

public static class EnumTranslation
{
    public static IReadOnlyList<string> ListTranslatedNames<TSource, TTarget>(Func<TSource, TTarget> translate)
        where TSource : struct, Enum
        where TTarget : struct, Enum
    {
        TSource[] values = Enum.GetValues<TSource>();
        IEnumerable<string> translatedNames = values
            .Select(translate)
            .Select(translated => translated.ToString());
        IReadOnlyList<string> names = [.. translatedNames];
        return names;
    }
}
```

Cómo está armada, paso por paso:

1. **Nombre** (`Método_Estado_Esperado`, regla 12.2.1): el método `ToRejection`, con cualquier motivo
   (`AnyReason`), conserva su nombre (`KeepsItsName`). La clase se llama como la clase examinada con el prefijo
   `Test` (regla 12.1.1), así que la prueba va en `TestRoomContractTranslator`, junto a las que ya había.
2. **Preparación.** `Enum.GetNames<RoomRejectionReason>()` da los 16 nombres del contrato en orden de valor. Es el
   resultado esperado.
3. **Ejecución.** `ListTranslatedNames` recibe el traductor como un valor: `RoomContractTranslator.ToRejection` sin
   paréntesis es el método mismo, no una llamada. Dentro, `Enum.GetValues` da los 16 valores en el mismo orden que
   `GetNames`, cada uno pasa por el traductor y del resultado se guarda el nombre. Los tipos entre `< >` van escritos
   porque C# no puede deducir el tipo de entrada solo a partir del nombre de un método.
4. **Verificación.** Una sola aserción (regla 12.3.2) compara las dos listas. Cuando falla, xUnit dice en qué
   posición difieren y qué esperaba. Esto salió al cambiar a propósito una entrada del diccionario del cliente:

```
Assert.Equal() Failure: Collections differ at index 14
Expected: "HostNotKickable"
Actual:   "NotHost"
```

**Por qué comparar nombres.** En 16 de las 17 enumeraciones cada valor del cliente se llama igual que el del
contrato. Eso permite usar el nombre como resultado esperado, sin escribir a mano las 94 parejas. Además, la prueba
recorre la enumeración completa, así que **también revisa los valores que se agreguen después**: si alguien agrega un
motivo al contrato y olvida el diccionario del cliente, el traductor lanza su excepción y la prueba falla. Lo
comprobé agregando un valor al contrato (sección 7).

**Por qué una clase aparte para `ListTranslatedNames`.** Las mismas cinco líneas (recorrer, traducir, sacar el
nombre, materializar) se repetirían en 16 pruebas de 11 clases. La regla 4.4.1 prohíbe repetir un bloque así, y como
lo usan varias clases, no cabe en una sola de ellas como método privado. Es una clase estática con un solo método,
en la raíz del proyecto porque sirve a todas las carpetas. Las restricciones `struct, Enum` hacen que el compilador
solo acepte enumeraciones en los dos lados.

**La otra prueba de cada enumeración** es la de motivo desconocido. Ya existía en 5 clases con esta forma, y las
nuevas la copian:

```csharp
    private const RoomRejectionReason UnknownReason = (RoomRejectionReason)99;

    [Fact]
    public void ToRejection_UnknownReason_ThrowsArgumentOutOfRangeException()
    {
        Action translate = () => RoomContractTranslator.ToRejection(UnknownReason);

        Assert.Throws<ArgumentOutOfRangeException>(translate);
    }
```

El 99 no es un número mágico: es una constante con nombre (regla 2.3.2) y representa a todos los valores fuera de la
enumeración. Para un diccionario o un `switch` cualquiera de ellos sigue el mismo camino, así que no hace falta
probar el borde exacto (el 16). Se usa 99 porque es lo que ya usaba el equipo en las otras 5 clases.

**Reglas del equipo que aplican aquí:**
- Preparación, ejecución y verificación separadas por una línea en blanco, sin comentarios (regla 12.3.1).
- Si los argumentos de una llamada se dividen, la línea termina en el paréntesis de apertura (regla 3.5.1).
- Las consultas LINQ con dos operadores van un operador por línea y se materializan aparte con `[.. consulta]`.
- Cada `return` devuelve una variable o una sola llamada; ningún método devuelve nulo.

### 4. Las demás pruebas del lote

Todas siguen el modelo. Cambia solo cómo llega el motivo al traductor:

**a) Traductor público que recibe el motivo** (8 enumeraciones): se pasa el método tal cual, como en el modelo.

**b) Motivo dentro de una falla** (8 enumeraciones: cuenta, perfil, partida y registro). El motivo viaja dentro de
una falla y el traductor público recibe la falla completa. Cada clase tiene un método privado que arma la falla,
la traduce y lee el resultado, y la prueba le pasa ese método a `ListTranslatedNames`:

```csharp
    private static AccountRestriction TranslateRestrictionReason(RestrictionReason reason)
    {
        var fault = new AccountRestrictedFault { Reason = reason };
        var failure = new FaultException<AccountRestrictedFault>(fault);
        var restricted = (AccountRestrictedException)AccountContractTranslator.ToServiceCallException(failure);
        return restricted.Restriction;
    }
```

`ToServiceCallException` devuelve `Exception`, así que hace falta la conversión a `AccountRestrictedException`. Si
el traductor devolviera otra excepción, la conversión fallaría con `InvalidCastException` y la prueba también. La
prueba de motivo desconocido usa el mismo método privado: `() => TranslateRestrictionReason(UnknownRestrictionReason)`.

**c) Un nombre que cambia: la búsqueda de partida.** `SearchRejectionReason.InvalidOptions` se traduce a
`SearchRejection.InvalidChoice`, así que aquí el nombre no sirve como resultado esperado. Se usa una teoría con las 5
parejas escritas a mano. Además, la traducción es privada de `MatchmakingClient`, así que la prueba pasa por
`StartSearch` con el servicio falso que ya existía (`FakeMatchmakingService`), como las 2 pruebas que reemplaza:

```csharp
    [Theory]
    [InlineData(SearchRejectionReason.NotificationsUnavailable, SearchRejection.NotificationsUnavailable)]
    [InlineData(SearchRejectionReason.UnfinishedMatch, SearchRejection.UnfinishedMatch)]
    [InlineData(SearchRejectionReason.InRoom, SearchRejection.InRoom)]
    [InlineData(SearchRejectionReason.GuestAccount, SearchRejection.GuestAccount)]
    [InlineData(SearchRejectionReason.InvalidOptions, SearchRejection.InvalidChoice)]
    public void StartSearch_AnyRejectionReason_ThrowsItsRejection(
        SearchRejectionReason reason,
        SearchRejection expected)
    {
        var fault = new SearchRejectedFault { Reason = reason };
        _service.Failure = new FaultException<SearchRejectedFault>(fault);
        Action startSearch = () => _matchmakingClient.StartSearch(SessionToken, _fourPlayersChoice);

        Exception? exception = Record.Exception(startSearch);

        var rejected = exception as SearchRejectedException;
        Assert.Equal(expected, rejected?.Rejection);
    }
```

Esta teoría tiene un límite: si se agrega un valor a `SearchRejectionReason`, nadie lo agrega a las filas y ninguna
prueba falla. Lo comprobé (sección 7). Ver la decisión N-3.

### 5. Las pruebas que este lote reemplaza

Las pruebas nuevas cubren todo lo que revisaban 13 pruebas que ya estaban en el proyecto: teorías con algunas parejas
escritas a mano y pruebas de un solo motivo. Propongo quitarlas en este mismo lote, porque cada caso que revisaban ya
lo revisa el recorrido de su enumeración (ver la decisión N-1):

| Clase | Pruebas que se quitan |
|---|---|
| `TestRoomContractTranslator` | `ToRejection_HostNotKickable_IsHostNotKickable`, `ToRejection_GuestAccount_IsGuestAccount` |
| `TestChatContractTranslator` | `ToRejection_KnownReason_MapsRejection` (4 filas de 6 valores) |
| `TestFriendContractTranslator` | `ToRejection_KnownReason_MapsRejection` (9 filas), `ToRejection_FriendLimitReached_MapsFriendLimitReached`, `ToRejection_GuestAccount_MapsGuestAccount` |
| `TestLeaderboardContractTranslator` | `ToRejection_KnownReason_MapsRejection` (3 filas) |
| `TestMatchHistoryContractTranslator` | `ToRejection_KnownReason_MapsRejection` (2 filas) |
| `TestRegistrationContractTranslator` | `ToVerificationRejection_Expired_IsExpired` |
| `TestAccountContractTranslator` | `ToServiceCallException_TwoFactorRejectedFault_MapsRejection` (7 filas), `ToServiceCallException_LoginCodeRejectedFault_MapsRejection` (3 filas) |
| `TestMatchmakingClient` | `StartSearch_GuestAccountFault_ThrowsGuestAccount`, `StartSearch_InvalidOptionsFault_ThrowsInvalidChoice` |

El conteo de casos queda casi igual (40 antes, 38 después), pero ahora cubre los 94 valores en lugar
de 33, y las 17 enumeraciones tienen su prueba de valor desconocido en lugar de 5.

### 6. Código completo

#### Archivos nuevos

`tests/Bastion.Client.Tests/EnumTranslation.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Bastion.Client.Tests;

public static class EnumTranslation
{
    public static IReadOnlyList<string> ListTranslatedNames<TSource, TTarget>(Func<TSource, TTarget> translate)
        where TSource : struct, Enum
        where TTarget : struct, Enum
    {
        TSource[] values = Enum.GetValues<TSource>();
        IEnumerable<string> translatedNames = values
            .Select(translate)
            .Select(translated => translated.ToString());
        IReadOnlyList<string> names = [.. translatedNames];
        return names;
    }
}
```

`tests/Bastion.Client.Tests/Rooms/TestRoomInvitationContractTranslator.cs`

```csharp
using System;
using System.Collections.Generic;
using Bastion.Client.Networking.Rooms;
using Bastion.Contracts.Rooms;
using Xunit;

namespace Bastion.Client.Tests.Rooms;

public sealed class TestRoomInvitationContractTranslator
{
    private const RoomInvitationRejectionReason UnknownReason = (RoomInvitationRejectionReason)99;

    [Fact]
    public void ToRejection_AnyReason_KeepsItsName()
    {
        string[] reasonNames = Enum.GetNames<RoomInvitationRejectionReason>();

        IReadOnlyList<string> rejectionNames = EnumTranslation.ListTranslatedNames<RoomInvitationRejectionReason, InvitationRejection>(
            RoomInvitationContractTranslator.ToRejection);

        Assert.Equal(reasonNames, rejectionNames);
    }

    [Fact]
    public void ToRejection_UnknownReason_ThrowsArgumentOutOfRangeException()
    {
        Action translate = () => RoomInvitationContractTranslator.ToRejection(UnknownReason);

        Assert.Throws<ArgumentOutOfRangeException>(translate);
    }
}
```

`tests/Bastion.Client.Tests/Reports/TestReportContractTranslator.cs`

```csharp
using System;
using System.Collections.Generic;
using Bastion.Client.Networking.Reports;
using Bastion.Contracts.Reports;
using Xunit;

namespace Bastion.Client.Tests.Reports;

public sealed class TestReportContractTranslator
{
    private const ReportRejectionReason UnknownReason = (ReportRejectionReason)99;

    [Fact]
    public void ToRejection_AnyReason_KeepsItsName()
    {
        string[] reasonNames = Enum.GetNames<ReportRejectionReason>();

        IReadOnlyList<string> rejectionNames = EnumTranslation.ListTranslatedNames<ReportRejectionReason, ReportRejection>(
            ReportContractTranslator.ToRejection);

        Assert.Equal(reasonNames, rejectionNames);
    }

    [Fact]
    public void ToRejection_UnknownReason_ThrowsArgumentOutOfRangeException()
    {
        Action translate = () => ReportContractTranslator.ToRejection(UnknownReason);

        Assert.Throws<ArgumentOutOfRangeException>(translate);
    }
}
```

`tests/Bastion.Client.Tests/Matches/TestMatchContractTranslator.cs`

```csharp
using System;
using System.Collections.Generic;
using System.ServiceModel;
using Bastion.Client.Networking.Matches;
using Bastion.Contracts.Matches;
using Xunit;

namespace Bastion.Client.Tests.Matches;

public sealed class TestMatchContractTranslator
{
    private const WallRejectionReason UnknownWallReason = (WallRejectionReason)99;
    private const DrawOfferRejectionReason UnknownDrawOfferReason = (DrawOfferRejectionReason)99;

    [Fact]
    public void ToIllegalWallException_AnyReason_KeepsItsName()
    {
        string[] reasonNames = Enum.GetNames<WallRejectionReason>();

        IReadOnlyList<string> rejectionNames = EnumTranslation.ListTranslatedNames<WallRejectionReason, WallPlacementRejection>(
            TranslateWallReason);

        Assert.Equal(reasonNames, rejectionNames);
    }

    [Fact]
    public void ToIllegalWallException_UnknownReason_ThrowsArgumentOutOfRangeException()
    {
        Action translate = () => TranslateWallReason(UnknownWallReason);

        Assert.Throws<ArgumentOutOfRangeException>(translate);
    }

    [Fact]
    public void ToDrawOfferRejectedException_AnyReason_KeepsItsName()
    {
        string[] reasonNames = Enum.GetNames<DrawOfferRejectionReason>();

        IReadOnlyList<string> refusalNames = EnumTranslation.ListTranslatedNames<DrawOfferRejectionReason, DrawOfferRefusal>(
            TranslateDrawOfferReason);

        Assert.Equal(reasonNames, refusalNames);
    }

    [Fact]
    public void ToDrawOfferRejectedException_UnknownReason_ThrowsArgumentOutOfRangeException()
    {
        Action translate = () => TranslateDrawOfferReason(UnknownDrawOfferReason);

        Assert.Throws<ArgumentOutOfRangeException>(translate);
    }

    private static WallPlacementRejection TranslateWallReason(WallRejectionReason reason)
    {
        var fault = new IllegalWallFault { Reason = reason };
        var failure = new FaultException<IllegalWallFault>(fault);
        var illegalWall = MatchContractTranslator.ToIllegalWallException(failure);
        return illegalWall.Rejection;
    }

    private static DrawOfferRefusal TranslateDrawOfferReason(DrawOfferRejectionReason reason)
    {
        var fault = new DrawOfferRejectedFault { Reason = reason };
        var failure = new FaultException<DrawOfferRejectedFault>(fault);
        var rejected = MatchContractTranslator.ToDrawOfferRejectedException(failure);
        return rejected.Refusal;
    }
}
```

`tests/Bastion.Client.Tests/Profiles/TestProfileContractTranslator.cs`

```csharp
using System;
using System.Collections.Generic;
using System.ServiceModel;
using Bastion.Client.Networking.Profiles;
using Bastion.Contracts.Profiles;
using Xunit;

namespace Bastion.Client.Tests.Profiles;

public sealed class TestProfileContractTranslator
{
    private const ProfileRejectionReason UnknownReason = (ProfileRejectionReason)99;

    [Fact]
    public void ToServiceCallException_AnyRejectionReason_KeepsItsName()
    {
        string[] reasonNames = Enum.GetNames<ProfileRejectionReason>();

        IReadOnlyList<string> rejectionNames = EnumTranslation.ListTranslatedNames<ProfileRejectionReason, ProfileRejection>(
            TranslateReason);

        Assert.Equal(reasonNames, rejectionNames);
    }

    [Fact]
    public void ToServiceCallException_UnknownRejectionReason_ThrowsArgumentOutOfRangeException()
    {
        Action translate = () => TranslateReason(UnknownReason);

        Assert.Throws<ArgumentOutOfRangeException>(translate);
    }

    private static ProfileRejection TranslateReason(ProfileRejectionReason reason)
    {
        var fault = new ProfileRejectedFault { Reason = reason };
        var failure = new FaultException<ProfileRejectedFault>(fault);
        var rejected = (ProfileRejectedException)ProfileContractTranslator.ToServiceCallException(failure);
        return rejected.Rejection;
    }
}
```

#### Archivos que cambian

Van como diferencias: las líneas con `-` se quitan y las de `+` se agregan; las demás solo dan contexto.

`tests/Bastion.Client.Tests/Rooms/TestRoomContractTranslator.cs`

```diff
@@ -1,4 +1,5 @@
 using System;
+using System.Collections.Generic;
 using Bastion.Client.Networking.Channels;
 using Bastion.Client.Networking.Rooms;
 using Bastion.Contracts.Notifications;
@@ -9,6 +10,8 @@ namespace Bastion.Client.Tests.Rooms;
 
 public sealed class TestRoomContractTranslator
 {
+    private const RoomRejectionReason UnknownReason = (RoomRejectionReason)99;
+
     [Fact]
     public void ToOwnRoom_NotInRoom_IsOutsideRoom()
     {
@@ -37,18 +40,21 @@ public sealed class TestRoomContractTranslator
     }
 
     [Fact]
-    public void ToRejection_HostNotKickable_IsHostNotKickable()
+    public void ToRejection_AnyReason_KeepsItsName()
     {
-        RoomRejection rejection = RoomContractTranslator.ToRejection(RoomRejectionReason.HostNotKickable);
+        string[] reasonNames = Enum.GetNames<RoomRejectionReason>();
+
+        IReadOnlyList<string> rejectionNames = EnumTranslation.ListTranslatedNames<RoomRejectionReason, RoomRejection>(
+            RoomContractTranslator.ToRejection);
 
-        Assert.Equal(RoomRejection.HostNotKickable, rejection);
+        Assert.Equal(reasonNames, rejectionNames);
     }
 
     [Fact]
-    public void ToRejection_GuestAccount_IsGuestAccount()
+    public void ToRejection_UnknownReason_ThrowsArgumentOutOfRangeException()
     {
-        RoomRejection rejection = RoomContractTranslator.ToRejection(RoomRejectionReason.GuestAccount);
+        Action translate = () => RoomContractTranslator.ToRejection(UnknownReason);
 
-        Assert.Equal(RoomRejection.GuestAccount, rejection);
+        Assert.Throws<ArgumentOutOfRangeException>(translate);
     }
 }
```

`tests/Bastion.Client.Tests/Chat/TestChatContractTranslator.cs`

```diff
@@ -1,4 +1,5 @@
 using System;
+using System.Collections.Generic;
 using Bastion.Client.Networking.Chat;
 using Bastion.Contracts.Chat;
 using Bastion.Contracts.Notifications;
@@ -11,6 +12,7 @@ public sealed class TestChatContractTranslator
     private const string SenderNickname = "luis_quo";
     private const string Text = "hello";
     private const int ConnectedPlayerCount = 4;
+    private const ChatRejectionReason UnknownReason = (ChatRejectionReason)99;
 
     private static readonly DateTime _sentAt = new(2026, 11, 5, 18, 0, 0, DateTimeKind.Utc);
 
@@ -84,16 +86,23 @@ public sealed class TestChatContractTranslator
         Assert.Equal(nickname, message.Author.Nickname);
     }
 
-    [Theory]
-    [InlineData(ChatRejectionReason.InvalidMessage, ChatRejection.InvalidMessage)]
-    [InlineData(ChatRejectionReason.Muted, ChatRejection.Muted)]
-    [InlineData(ChatRejectionReason.BannedTerm, ChatRejection.BannedTerm)]
-    [InlineData(ChatRejectionReason.TooFast, ChatRejection.TooFast)]
-    public void ToRejection_KnownReason_MapsRejection(ChatRejectionReason reason, ChatRejection expected)
+    [Fact]
+    public void ToRejection_AnyReason_KeepsItsName()
+    {
+        string[] reasonNames = Enum.GetNames<ChatRejectionReason>();
+
+        IReadOnlyList<string> rejectionNames = EnumTranslation.ListTranslatedNames<ChatRejectionReason, ChatRejection>(
+            ChatContractTranslator.ToRejection);
+
+        Assert.Equal(reasonNames, rejectionNames);
+    }
+
+    [Fact]
+    public void ToRejection_UnknownReason_ThrowsArgumentOutOfRangeException()
     {
-        ChatRejection rejection = ChatContractTranslator.ToRejection(reason);
+        Action translate = () => ChatContractTranslator.ToRejection(UnknownReason);
 
-        Assert.Equal(expected, rejection);
+        Assert.Throws<ArgumentOutOfRangeException>(translate);
     }
 
     private static LobbyChatLog CreateOwnMessageLog()
```

`tests/Bastion.Client.Tests/Friends/TestFriendContractTranslator.cs`

```diff
@@ -104,39 +104,14 @@ public sealed class TestFriendContractTranslator
     }
 
     [Fact]
-    public void ToRejection_FriendLimitReached_MapsFriendLimitReached()
+    public void ToRejection_AnyReason_KeepsItsName()
     {
-        FriendshipRejection rejection = FriendContractTranslator.ToRejection(
-            FriendshipRejectionReason.FriendLimitReached);
+        string[] reasonNames = Enum.GetNames<FriendshipRejectionReason>();
 
-        Assert.Equal(FriendshipRejection.FriendLimitReached, rejection);
-    }
-
-    [Fact]
-    public void ToRejection_GuestAccount_MapsGuestAccount()
-    {
-        FriendshipRejection rejection = FriendContractTranslator.ToRejection(FriendshipRejectionReason.GuestAccount);
-
-        Assert.Equal(FriendshipRejection.GuestAccount, rejection);
-    }
-
-    [Theory]
-    [InlineData(FriendshipRejectionReason.PlayerNotFound, FriendshipRejection.PlayerNotFound)]
-    [InlineData(FriendshipRejectionReason.OwnAccount, FriendshipRejection.OwnAccount)]
-    [InlineData(FriendshipRejectionReason.AlreadyFriends, FriendshipRejection.AlreadyFriends)]
-    [InlineData(FriendshipRejectionReason.RequestAlreadySent, FriendshipRejection.RequestAlreadySent)]
-    [InlineData(FriendshipRejectionReason.FriendLimitReached, FriendshipRejection.FriendLimitReached)]
-    [InlineData(FriendshipRejectionReason.RecipientFriendLimitReached, FriendshipRejection.RecipientFriendLimitReached)]
-    [InlineData(FriendshipRejectionReason.RequestNotFound, FriendshipRejection.RequestNotFound)]
-    [InlineData(FriendshipRejectionReason.NotFriends, FriendshipRejection.NotFriends)]
-    [InlineData(FriendshipRejectionReason.GuestAccount, FriendshipRejection.GuestAccount)]
-    public void ToRejection_KnownReason_MapsRejection(
-        FriendshipRejectionReason reason,
-        FriendshipRejection expected)
-    {
-        FriendshipRejection rejection = FriendContractTranslator.ToRejection(reason);
+        IReadOnlyList<string> rejectionNames = EnumTranslation.ListTranslatedNames<FriendshipRejectionReason, FriendshipRejection>(
+            FriendContractTranslator.ToRejection);
 
-        Assert.Equal(expected, rejection);
+        Assert.Equal(reasonNames, rejectionNames);
     }
 
     [Fact]
```

`tests/Bastion.Client.Tests/Ranking/TestLeaderboardContractTranslator.cs`

```diff
@@ -221,15 +221,15 @@ public sealed class TestLeaderboardContractTranslator
         Assert.Equal(_eloSummary, first.EloSummary);
     }
 
-    [Theory]
-    [InlineData(LeaderboardRejectionReason.GuestAccount, RankingRejection.GuestAccount)]
-    [InlineData(LeaderboardRejectionReason.MissingQuery, RankingRejection.MissingQuery)]
-    [InlineData(LeaderboardRejectionReason.GameModeUnavailable, RankingRejection.GameModeUnavailable)]
-    public void ToRejection_KnownReason_MapsRejection(LeaderboardRejectionReason reason, RankingRejection expected)
+    [Fact]
+    public void ToRejection_AnyReason_KeepsItsName()
     {
-        RankingRejection rejection = LeaderboardContractTranslator.ToRejection(reason);
+        string[] reasonNames = Enum.GetNames<LeaderboardRejectionReason>();
+
+        IReadOnlyList<string> rejectionNames = EnumTranslation.ListTranslatedNames<LeaderboardRejectionReason, RankingRejection>(
+            LeaderboardContractTranslator.ToRejection);
 
-        Assert.Equal(expected, rejection);
+        Assert.Equal(reasonNames, rejectionNames);
     }
 
     [Fact]
```

`tests/Bastion.Client.Tests/MatchHistory/TestMatchHistoryContractTranslator.cs`

```diff
@@ -1,4 +1,5 @@
 using System;
+using System.Collections.Generic;
 using Bastion.Client.Networking.MatchHistory;
 using Bastion.Contracts.MatchHistory;
 using Xunit;
@@ -9,16 +10,15 @@ public sealed class TestMatchHistoryContractTranslator
 {
     private const MatchHistoryRejectionReason UnknownReason = (MatchHistoryRejectionReason)99;
 
-    [Theory]
-    [InlineData(MatchHistoryRejectionReason.InvalidSelection, MatchHistoryRejection.InvalidSelection)]
-    [InlineData(MatchHistoryRejectionReason.GuestAccount, MatchHistoryRejection.GuestAccount)]
-    public void ToRejection_KnownReason_MapsRejection(
-        MatchHistoryRejectionReason reason,
-        MatchHistoryRejection expected)
+    [Fact]
+    public void ToRejection_AnyReason_KeepsItsName()
     {
-        MatchHistoryRejection rejection = MatchHistoryContractTranslator.ToRejection(reason);
+        string[] reasonNames = Enum.GetNames<MatchHistoryRejectionReason>();
+
+        IReadOnlyList<string> rejectionNames = EnumTranslation.ListTranslatedNames<MatchHistoryRejectionReason, MatchHistoryRejection>(
+            MatchHistoryContractTranslator.ToRejection);
 
-        Assert.Equal(expected, rejection);
+        Assert.Equal(reasonNames, rejectionNames);
     }
 
     [Fact]
```

`tests/Bastion.Client.Tests/Registrations/TestRegistrationContractTranslator.cs`

```diff
@@ -1,4 +1,5 @@
 using System;
+using System.Collections.Generic;
 using Bastion.Client.Networking.Registrations;
 using Bastion.Contracts.Registrations;
 using Xunit;
@@ -17,6 +18,8 @@ public sealed class TestRegistrationContractTranslator
     private const string CurrentTermsVersion = "2026.2";
     private const string FirstSuggestion = "marta_muros1";
     private const string SecondSuggestion = "marta_muros2";
+    private const RegistrationRejectionReason UnknownRegistrationReason = (RegistrationRejectionReason)99;
+    private const EmailVerificationRejectionReason UnknownVerificationReason = (EmailVerificationRejectionReason)99;
 
     private static readonly DateOnly _birthDate = new(2010, 6, 15);
     private static readonly DateTime _birthDateAtMidnight = new(2010, 6, 15);
@@ -135,12 +138,48 @@ public sealed class TestRegistrationContractTranslator
     }
 
     [Fact]
-    public void ToVerificationRejection_Expired_IsExpired()
+    public void ToRejection_AnyReason_KeepsItsName()
     {
-        var rejection = RegistrationContractTranslator.ToEmailVerificationRejection(
-            EmailVerificationRejectionReason.Expired);
+        string[] reasonNames = Enum.GetNames<RegistrationRejectionReason>();
 
-        Assert.Equal(EmailVerificationRejection.Expired, rejection);
+        IReadOnlyList<string> problemNames = EnumTranslation.ListTranslatedNames<RegistrationRejectionReason, RegistrationProblem>(
+            TranslateRegistrationReason);
+
+        Assert.Equal(reasonNames, problemNames);
+    }
+
+    [Fact]
+    public void ToRejection_UnknownReason_ThrowsArgumentOutOfRangeException()
+    {
+        Action translate = () => TranslateRegistrationReason(UnknownRegistrationReason);
+
+        Assert.Throws<ArgumentOutOfRangeException>(translate);
+    }
+
+    [Fact]
+    public void ToEmailVerificationRejection_AnyReason_KeepsItsName()
+    {
+        string[] reasonNames = Enum.GetNames<EmailVerificationRejectionReason>();
+
+        IReadOnlyList<string> rejectionNames = EnumTranslation.ListTranslatedNames<EmailVerificationRejectionReason, EmailVerificationRejection>(
+            RegistrationContractTranslator.ToEmailVerificationRejection);
+
+        Assert.Equal(reasonNames, rejectionNames);
+    }
+
+    [Fact]
+    public void ToEmailVerificationRejection_UnknownReason_ThrowsArgumentOutOfRangeException()
+    {
+        Action translate = () => RegistrationContractTranslator.ToEmailVerificationRejection(UnknownVerificationReason);
+
+        Assert.Throws<ArgumentOutOfRangeException>(translate);
+    }
+
+    private static RegistrationProblem TranslateRegistrationReason(RegistrationRejectionReason reason)
+    {
+        var fault = new RegistrationRejectedFault { Reason = reason };
+        RegistrationRejection rejection = RegistrationContractTranslator.ToRejection(fault);
+        return rejection.Problem;
     }
 
     private static AccountRegistration CreateRegistration(string nickname, string email)
```

`tests/Bastion.Client.Tests/Accounts/TestAccountContractTranslator.cs`

```diff
@@ -1,4 +1,5 @@
 using System;
+using System.Collections.Generic;
 using System.ServiceModel;
 using Bastion.Client.Networking.Accounts;
 using Bastion.Contracts.Accounts;
@@ -10,27 +11,20 @@ public sealed class TestAccountContractTranslator
 {
     private const TwoFactorRejectionReason UnknownReason = (TwoFactorRejectionReason)99;
     private const LoginCodeRejectionReason UnknownLoginCodeReason = (LoginCodeRejectionReason)99;
+    private const RestrictionReason UnknownRestrictionReason = (RestrictionReason)99;
+    private const PasswordChangeRejectionReason UnknownPasswordChangeReason = (PasswordChangeRejectionReason)99;
     private const int TwoAttemptsLeft = 2;
     private const int RetryAfterMinutes = 42;
 
-    [Theory]
-    [InlineData(TwoFactorRejectionReason.WrongCode, TwoFactorRejection.WrongCode)]
-    [InlineData(TwoFactorRejectionReason.AttemptsExhausted, TwoFactorRejection.AttemptsExhausted)]
-    [InlineData(TwoFactorRejectionReason.CodeAlreadyUsed, TwoFactorRejection.CodeAlreadyUsed)]
-    [InlineData(TwoFactorRejectionReason.WrongPassword, TwoFactorRejection.WrongPassword)]
-    [InlineData(TwoFactorRejectionReason.AlreadyEnabled, TwoFactorRejection.AlreadyEnabled)]
-    [InlineData(TwoFactorRejectionReason.AlreadyDisabled, TwoFactorRejection.AlreadyDisabled)]
-    [InlineData(TwoFactorRejectionReason.GuestAccount, TwoFactorRejection.GuestAccount)]
-    public void ToServiceCallException_TwoFactorRejectedFault_MapsRejection(
-        TwoFactorRejectionReason reason,
-        TwoFactorRejection expected)
+    [Fact]
+    public void ToServiceCallException_AnyTwoFactorReason_KeepsItsName()
     {
-        FaultException<TwoFactorRejectedFault> failure = CreateTwoFactorRejectedFault(reason);
+        string[] reasonNames = Enum.GetNames<TwoFactorRejectionReason>();
 
-        Exception translated = AccountContractTranslator.ToServiceCallException(failure);
+        IReadOnlyList<string> rejectionNames = EnumTranslation.ListTranslatedNames<TwoFactorRejectionReason, TwoFactorRejection>(
+            TranslateTwoFactorReason);
 
-        var rejected = translated as TwoFactorRejectedException;
-        Assert.Equal(expected, rejected?.Rejection);
+        Assert.Equal(reasonNames, rejectionNames);
     }
 
     [Fact]
@@ -43,20 +37,15 @@ public sealed class TestAccountContractTranslator
         Assert.Throws<ArgumentOutOfRangeException>(translate);
     }
 
-    [Theory]
-    [InlineData(LoginCodeRejectionReason.WrongCode, LoginCodeRejection.WrongCode)]
-    [InlineData(LoginCodeRejectionReason.AttemptsExhausted, LoginCodeRejection.AttemptsExhausted)]
-    [InlineData(LoginCodeRejectionReason.CodeAlreadyUsed, LoginCodeRejection.CodeAlreadyUsed)]
-    public void ToServiceCallException_LoginCodeRejectedFault_MapsRejection(
-        LoginCodeRejectionReason reason,
-        LoginCodeRejection expected)
+    [Fact]
+    public void ToServiceCallException_AnyLoginCodeReason_KeepsItsName()
     {
-        FaultException<LoginCodeRejectedFault> failure = CreateLoginCodeRejectedFault(reason);
+        string[] reasonNames = Enum.GetNames<LoginCodeRejectionReason>();
 
-        Exception translated = AccountContractTranslator.ToServiceCallException(failure);
+        IReadOnlyList<string> rejectionNames = EnumTranslation.ListTranslatedNames<LoginCodeRejectionReason, LoginCodeRejection>(
+            TranslateLoginCodeReason);
 
-        var rejected = translated as LoginCodeRejectedException;
-        Assert.Equal(expected, rejected?.Rejection);
+        Assert.Equal(reasonNames, rejectionNames);
     }
 
     [Fact]
@@ -85,6 +74,44 @@ public sealed class TestAccountContractTranslator
         Assert.Throws<ArgumentOutOfRangeException>(translate);
     }
 
+    [Fact]
+    public void ToServiceCallException_AnyRestrictionReason_KeepsItsName()
+    {
+        string[] reasonNames = Enum.GetNames<RestrictionReason>();
+
+        IReadOnlyList<string> restrictionNames = EnumTranslation.ListTranslatedNames<RestrictionReason, AccountRestriction>(
+            TranslateRestrictionReason);
+
+        Assert.Equal(reasonNames, restrictionNames);
+    }
+
+    [Fact]
+    public void ToServiceCallException_UnknownRestrictionReason_ThrowsArgumentOutOfRangeException()
+    {
+        Action translate = () => TranslateRestrictionReason(UnknownRestrictionReason);
+
+        Assert.Throws<ArgumentOutOfRangeException>(translate);
+    }
+
+    [Fact]
+    public void ToServiceCallException_AnyPasswordChangeReason_KeepsItsName()
+    {
+        string[] reasonNames = Enum.GetNames<PasswordChangeRejectionReason>();
+
+        IReadOnlyList<string> rejectionNames = EnumTranslation.ListTranslatedNames<PasswordChangeRejectionReason, PasswordChangeRejection>(
+            TranslatePasswordChangeReason);
+
+        Assert.Equal(reasonNames, rejectionNames);
+    }
+
+    [Fact]
+    public void ToServiceCallException_UnknownPasswordChangeReason_ThrowsArgumentOutOfRangeException()
+    {
+        Action translate = () => TranslatePasswordChangeReason(UnknownPasswordChangeReason);
+
+        Assert.Throws<ArgumentOutOfRangeException>(translate);
+    }
+
     [Fact]
     public void ToServiceCallException_GuestEntryRejectedFault_KeepsTheMinutesToWait()
     {
@@ -108,4 +135,34 @@ public sealed class TestAccountContractTranslator
         var fault = new LoginCodeRejectedFault { Reason = reason };
         return new FaultException<LoginCodeRejectedFault>(fault);
     }
+
+    private static TwoFactorRejection TranslateTwoFactorReason(TwoFactorRejectionReason reason)
+    {
+        FaultException<TwoFactorRejectedFault> failure = CreateTwoFactorRejectedFault(reason);
+        var rejected = (TwoFactorRejectedException)AccountContractTranslator.ToServiceCallException(failure);
+        return rejected.Rejection;
+    }
+
+    private static LoginCodeRejection TranslateLoginCodeReason(LoginCodeRejectionReason reason)
+    {
+        FaultException<LoginCodeRejectedFault> failure = CreateLoginCodeRejectedFault(reason);
+        var rejected = (LoginCodeRejectedException)AccountContractTranslator.ToServiceCallException(failure);
+        return rejected.Rejection;
+    }
+
+    private static AccountRestriction TranslateRestrictionReason(RestrictionReason reason)
+    {
+        var fault = new AccountRestrictedFault { Reason = reason };
+        var failure = new FaultException<AccountRestrictedFault>(fault);
+        var restricted = (AccountRestrictedException)AccountContractTranslator.ToServiceCallException(failure);
+        return restricted.Restriction;
+    }
+
+    private static PasswordChangeRejection TranslatePasswordChangeReason(PasswordChangeRejectionReason reason)
+    {
+        var fault = new PasswordChangeRejectedFault { Reason = reason };
+        var failure = new FaultException<PasswordChangeRejectedFault>(fault);
+        var rejected = (PasswordChangeRejectedException)AccountContractTranslator.ToServiceCallException(failure);
+        return rejected.Rejection;
+    }
 }
```

`tests/Bastion.Client.Tests/Matchmaking/TestMatchmakingClient.cs`

```diff
@@ -10,6 +10,7 @@ namespace Bastion.Client.Tests.Matchmaking;
 public sealed class TestMatchmakingClient
 {
     private const string SessionToken = "session-token";
+    private const SearchRejectionReason UnknownReason = (SearchRejectionReason)99;
     private const byte TenMinutes = 10;
 
     private static readonly RankedSearchChoice _fourPlayersChoice =
@@ -25,30 +26,35 @@ public sealed class TestMatchmakingClient
         _matchmakingClient = new MatchmakingClient(channel, notificationClient);
     }
 
-    [Fact]
-    public void StartSearch_GuestAccountFault_ThrowsGuestAccount()
+    [Theory]
+    [InlineData(SearchRejectionReason.NotificationsUnavailable, SearchRejection.NotificationsUnavailable)]
+    [InlineData(SearchRejectionReason.UnfinishedMatch, SearchRejection.UnfinishedMatch)]
+    [InlineData(SearchRejectionReason.InRoom, SearchRejection.InRoom)]
+    [InlineData(SearchRejectionReason.GuestAccount, SearchRejection.GuestAccount)]
+    [InlineData(SearchRejectionReason.InvalidOptions, SearchRejection.InvalidChoice)]
+    public void StartSearch_AnyRejectionReason_ThrowsItsRejection(
+        SearchRejectionReason reason,
+        SearchRejection expected)
     {
-        var fault = new SearchRejectedFault { Reason = SearchRejectionReason.GuestAccount };
+        var fault = new SearchRejectedFault { Reason = reason };
         _service.Failure = new FaultException<SearchRejectedFault>(fault);
         Action startSearch = () => _matchmakingClient.StartSearch(SessionToken, _fourPlayersChoice);
 
         Exception? exception = Record.Exception(startSearch);
 
         var rejected = exception as SearchRejectedException;
-        Assert.Equal(SearchRejection.GuestAccount, rejected?.Rejection);
+        Assert.Equal(expected, rejected?.Rejection);
     }
 
     [Fact]
-    public void StartSearch_InvalidOptionsFault_ThrowsInvalidChoice()
+    public void StartSearch_UnknownRejectionReason_ThrowsArgumentOutOfRangeException()
     {
-        var fault = new SearchRejectedFault { Reason = SearchRejectionReason.InvalidOptions };
+        var fault = new SearchRejectedFault { Reason = UnknownReason };
         _service.Failure = new FaultException<SearchRejectedFault>(fault);
-        Action startSearch = () => _matchmakingClient.StartSearch(SessionToken, _fourPlayersChoice);
 
-        Exception? exception = Record.Exception(startSearch);
+        Action startSearch = () => _matchmakingClient.StartSearch(SessionToken, _fourPlayersChoice);
 
-        var rejected = exception as SearchRejectedException;
-        Assert.Equal(SearchRejection.InvalidChoice, rejected?.Rejection);
+        Assert.Throws<ArgumentOutOfRangeException>(startSearch);
     }
 
     [Fact]
```

### 7. Cómo lo comprobé

En una copia limpia de la rama `communication-tests`, con solo los archivos de este lote:

- El proyecto compila con 0 errores y 0 avisos, con las reglas de estilo del repositorio activas.
- Pasan las 1 034 pruebas de `Bastion.Client.Tests`.
- Rompí a propósito el código del cliente de red, un cambio a la vez, y corrí todas las pruebas del proyecto
  después de cada uno. Para cada enumeración hice dos cambios:
  - intercambiar las traducciones de sus dos primeros valores;
  - quitar la excepción del valor desconocido, para que el traductor devuelva un rechazo cualquiera.

| Enumeración | Cambio a propósito | Prueba que lo detectó |
|---|---|---|
| `RoomRejectionReason` | se cruzan `RoomRejection.NotificationsUnavailable` y `RoomRejection.UnfinishedMatch` | `TestRoomContractTranslator.ToRejection_AnyReason_KeepsItsName` |
| `RoomRejectionReason` | el valor desconocido ya no lanza | `TestRoomContractTranslator.ToRejection_UnknownReason_ThrowsArgumentOutOfRangeException` |
| `RoomInvitationRejectionReason` | se cruzan `InvitationRejection.GuestAccount` y `InvitationRejection.NotFriends` | `TestRoomInvitationContractTranslator.ToRejection_AnyReason_KeepsItsName` |
| `RoomInvitationRejectionReason` | el valor desconocido ya no lanza | `TestRoomInvitationContractTranslator.ToRejection_UnknownReason_ThrowsArgumentOutOfRangeException` |
| `ChatRejectionReason` | se cruzan `ChatRejection.InvalidMessage` y `ChatRejection.Muted` | `TestChatContractTranslator.ToRejection_AnyReason_KeepsItsName` |
| `ChatRejectionReason` | el valor desconocido cae en un valor por omisión | `TestChatContractTranslator.ToRejection_UnknownReason_ThrowsArgumentOutOfRangeException` |
| `FriendshipRejectionReason` | se cruzan `FriendshipRejection.PlayerNotFound` y `FriendshipRejection.OwnAccount` | `TestFriendContractTranslator.ToRejection_AnyReason_KeepsItsName` |
| `FriendshipRejectionReason` | el valor desconocido ya no lanza | `TestFriendContractTranslator.ToRejection_UnknownReason_ThrowsArgumentOutOfRangeException` |
| `LeaderboardRejectionReason` | se cruzan `RankingRejection.GuestAccount` y `RankingRejection.MissingQuery` | `TestLeaderboardContractTranslator.ToRejection_AnyReason_KeepsItsName` |
| `LeaderboardRejectionReason` | el valor desconocido cae en un valor por omisión | `TestLeaderboardContractTranslator.ToRejection_UnknownReason_ThrowsArgumentOutOfRangeException` |
| `MatchHistoryRejectionReason` | se cruzan `MatchHistoryRejection.InvalidSelection` y `MatchHistoryRejection.GuestAccount` | `TestMatchHistoryContractTranslator.ToRejection_AnyReason_KeepsItsName` |
| `MatchHistoryRejectionReason` | el valor desconocido ya no lanza | `TestMatchHistoryContractTranslator.ToRejection_UnknownReason_ThrowsArgumentOutOfRangeException` |
| `ReportRejectionReason` | se cruzan `ReportRejection.GuestAccount` y `ReportRejection.InvalidTarget` | `TestReportContractTranslator.ToRejection_AnyReason_KeepsItsName` |
| `ReportRejectionReason` | el valor desconocido ya no lanza | `TestReportContractTranslator.ToRejection_UnknownReason_ThrowsArgumentOutOfRangeException` |
| `EmailVerificationRejectionReason` | se cruzan `EmailVerificationRejection.Invalid` y `EmailVerificationRejection.Expired` | `TestRegistrationContractTranslator.ToEmailVerificationRejection_AnyReason_KeepsItsName`; `TestRegistrationClient.VerifyEmail_ExpiredFault_ThrowsExpired` |
| `EmailVerificationRejectionReason` | el valor desconocido ya no lanza | `TestRegistrationContractTranslator.ToEmailVerificationRejection_UnknownReason_ThrowsArgumentOutOfRangeException` |
| `RegistrationRejectionReason` | se cruzan `RegistrationProblem.InvalidData` y `RegistrationProblem.NicknameNotAllowed` | `TestRegistrationContractTranslator.ToRejection_AnyReason_KeepsItsName` |
| `RegistrationRejectionReason` | el valor desconocido ya no lanza | `TestRegistrationContractTranslator.ToRejection_UnknownReason_ThrowsArgumentOutOfRangeException` |
| `DrawOfferRejectionReason` | se cruzan `DrawOfferRefusal.NotTwoPlayers` y `DrawOfferRefusal.AlreadyOffered` | `TestMatchContractTranslator.ToDrawOfferRejectedException_AnyReason_KeepsItsName` |
| `DrawOfferRejectionReason` | el valor desconocido cae en un valor por omisión | `TestMatchContractTranslator.ToDrawOfferRejectedException_UnknownReason_ThrowsArgumentOutOfRangeException` |
| `WallRejectionReason` | se cruzan `WallPlacementRejection.NoWallsLeft` y `WallPlacementRejection.OutOfBoard` | `TestMatchContractTranslator.ToIllegalWallException_AnyReason_KeepsItsName` |
| `WallRejectionReason` | el valor desconocido cae en un valor por omisión | `TestMatchContractTranslator.ToIllegalWallException_UnknownReason_ThrowsArgumentOutOfRangeException` |
| `RestrictionReason` | se cruzan `AccountRestriction.Locked` y `AccountRestriction.Pending` | `TestAccountContractTranslator.ToServiceCallException_AnyRestrictionReason_KeepsItsName` |
| `RestrictionReason` | el valor desconocido ya no lanza | `TestAccountContractTranslator.ToServiceCallException_UnknownRestrictionReason_ThrowsArgumentOutOfRangeException` |
| `TwoFactorRejectionReason` | se cruzan `TwoFactorRejection.WrongCode` y `TwoFactorRejection.AttemptsExhausted` | `TestAccountContractTranslator.ToServiceCallException_AnyTwoFactorReason_KeepsItsName` |
| `TwoFactorRejectionReason` | el valor desconocido ya no lanza | `TestAccountContractTranslator.ToServiceCallException_UnknownTwoFactorReason_ThrowsArgumentOutOfRangeException` |
| `LoginCodeRejectionReason` | se cruzan `LoginCodeRejection.WrongCode` y `LoginCodeRejection.AttemptsExhausted` | `TestAccountContractTranslator.ToServiceCallException_AnyLoginCodeReason_KeepsItsName` |
| `LoginCodeRejectionReason` | el valor desconocido ya no lanza | `TestAccountContractTranslator.ToServiceCallException_UnknownLoginCodeReason_ThrowsArgumentOutOfRangeException` |
| `PasswordChangeRejectionReason` | se cruzan `PasswordChangeRejection.WrongPassword` y `PasswordChangeRejection.SamePassword` | `TestAccountContractTranslator.ToServiceCallException_AnyPasswordChangeReason_KeepsItsName` |
| `PasswordChangeRejectionReason` | el valor desconocido ya no lanza | `TestAccountContractTranslator.ToServiceCallException_UnknownPasswordChangeReason_ThrowsArgumentOutOfRangeException` |
| `ProfileRejectionReason` | se cruzan `ProfileRejection.GuestAccount` y `ProfileRejection.UnknownIcon` | `TestProfileContractTranslator.ToServiceCallException_AnyRejectionReason_KeepsItsName` |
| `ProfileRejectionReason` | el valor desconocido ya no lanza | `TestProfileContractTranslator.ToServiceCallException_UnknownRejectionReason_ThrowsArgumentOutOfRangeException` |
| `SearchRejectionReason` | se cruzan `SearchRejection.NotificationsUnavailable` y `SearchRejection.UnfinishedMatch` | 2 filas de la teoría de búsqueda |
| `SearchRejectionReason` | el valor desconocido cae en un valor por omisión | `TestMatchmakingClient.StartSearch_UnknownRejectionReason_ThrowsArgumentOutOfRangeException` |
| `RoomRejectionReason` | valor nuevo en el contrato sin traducción en el cliente | `TestRoomContractTranslator.ToRejection_AnyReason_KeepsItsName` |
| `SearchRejectionReason` | valor nuevo en el contrato sin traducción en el cliente | ninguna (es la limitación de la búsqueda) |

Al restaurar el código, las 1 034 pruebas volvieron a pasar.

### 8. Decisiones que te dejo

- **N-1. Quitar ya las 13 pruebas repetidas.** El plan dejaba la limpieza para el lote 10. Propongo hacerla aquí,
  porque son los mismos archivos y las pruebas nuevas cubren exactamente lo mismo. Si prefieres esperar, el lote se
  aplica igual, solo sin las líneas `-` de esas pruebas.
- **N-2. Nombre y lugar de `EnumTranslation`.** Va en la raíz de `Bastion.Client.Tests` porque la usan 11 clases de
  carpetas distintas. El lote 6 (motivos en el servidor) va a necesitar lo mismo en `Bastion.Server.Host.Tests`;
  entonces se puede mover a `Bastion.TestDoubles`, que comparten los dos proyectos, en lugar de copiarla.
- **N-3. El límite de la búsqueda de partida.** Hay dos caminos:
  - dejar la teoría como está y aceptar el límite (lo que propongo);
  - cambiar en el cliente `SearchRejection.InvalidChoice` a `InvalidOptions` para usar el mismo molde que las otras
    16. Eso toca código del programa y las pantallas que muestran el mensaje, así que no es parte de un lote de
    pruebas.
