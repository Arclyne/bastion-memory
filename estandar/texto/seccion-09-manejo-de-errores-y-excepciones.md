---
tipo: estandar-texto
seccion: 9
verificado: 2027-01-02 (copia literal de pdftotext del PDF v2.8; ver [[estandar-v2.8]])
---
# 9. Manejo de Errores y Excepciones

> **No se modifica.** Es el texto del estándar v2.8, la versión final ([[estandar-v2.8]]). Si el código no coincide, cambia el código.

```text
9.     Manejo de Errores y Excepciones
9.1.     Convenciones
9.1.1.    Regla: variable de excepción nombrada ex
    Regla: Toda variable de excepción que sí se utiliza en el bloque catch se nombra ex.
    Descripción: Convención propia del proyecto para mantener los bloques catch predecibles
en todo el equipo (McConnell, 2004).
    Código correcto:
try
{
    _board.MovePlayer(player, destination);
}
catch (InvalidMoveException ex)
{
    _logger.Warn($"Move rejected. Player={player.Name}.", ex);
}

      Código incorrecto:
try
{
    _board.MovePlayer(player, destination);
}
catch (InvalidMoveException exception)


                                               66
{
      _logger.Warn($"Move rejected. Player={player.Name}.", exception);
}


9.1.2.    Regla: orden de las cláusulas catch
    Regla: Varias cláusulas catch en un mismo try se ordenan del tipo más derivado al menos
derivado (Microsoft, 2025a).
    Descripción: Con herencia directa entre los tipos, como abajo, el compilador rechaza el
orden incorrecto con un error: no es solo preferencia de estilo.
    Código correcto:
try
{
    _board.MovePlayer(player, ParsePosition(rawDestination));
}
catch (ArgumentOutOfRangeException ex)
{
    _logger.Warn($"Position is outside the board. Player={player.Name}.", ex);
}
catch (ArgumentException ex)
{
    _logger.Warn($"Position format is invalid. Player={player.Name}.", ex);
}

      Código incorrecto (no compila — CS0160):
try
{
    _board.MovePlayer(player, ParsePosition(rawDestination));
}
catch (ArgumentException ex)
{
    _logger.Warn($"Position format is invalid. Player={player.Name}.", ex);
}
catch (ArgumentOutOfRangeException ex)
{
    _logger.Warn($"Position is outside the board. Player={player.Name}.", ex);
}


9.2.     Excepciones Encadenadas
9.2.1.    Regla: preservar la excepción original como causa
    Regla: Cuando una excepción se traduce a otro tipo porque la capa actual puede aportar
contexto útil, se conserva la excepción original como innerException. Se prefiere un tipo predefi-
nido de .NET y solo se utiliza una excepción personalizada cuando el llamador necesita distinguir
una condición propia del dominio (Microsoft, 2025a).
    Excepción: En la frontera de red, el servicio que responde a un cliente remoto descarta
la excepción original al traducirla al fallo que recibe el cliente, siempre que antes la registre
con Error (Sección 11.1). La causa original contiene la traza de la pila, nombres de tablas y
mensajes del motor de base de datos; enviarla al cliente expone información interna, y como
innerException de un fallo de red no llega al cliente. Es la debilidad CWE-209 (MITRE, 2026),
un mensaje de error que incluye información sensible sobre el entorno, los usuarios o los datos, y
esta excepción aplica una de sus mitigaciones:


                                               67
       Create default error pages or messages that do not leak any information. (sección
       Potential Mitigations, mitigación 7)

      Código correcto:
try
{
    _board.SaveState(currentState);
}
catch (IOException ex)
{
    throw new InvalidOperationException("Failed to persist game state.", ex);
}

      Código incorrecto:
try
{
    _board.SaveState(currentState);
}
catch (IOException ex)
{
    throw new InvalidOperationException("Failed to persist game state: " + ex.Message);
}

      Código correcto (frontera de red):
public MatchSummary SaveMatch(MatchResult result)
{
    try
    {
        return _matchArchive.Save(result);
    }
    catch (DbUpdateException ex)
    {
        _logger.Error($"The match could not be saved. MatchId={result.MatchId}", ex);
        throw new FaultException(MatchServerFailureReason);
    }
}

      Código incorrecto (frontera de red):
public MatchSummary SaveMatch(MatchResult result)
{
    try
    {
        return _matchArchive.Save(result);
    }
    catch (DbUpdateException ex)
    {
        throw new FaultException(ex.ToString());
    }
}


9.2.2.    Regla: throw; en lugar de throw ex;
   Regla: Al relanzar la misma excepción capturada, se usa throw; sin especificar la variable
(Microsoft, 2026a).



                                              68
   Descripción: throw ex; reinicia la traza de la pila; throw; conserva la original completa
(Microsoft, 2025a). La referencia de C# (Microsoft, 2026a) pide relanzar dentro del catch con
throw;, que conserva la traza original de la excepción, y lo contrasta con la otra forma:
       In contrast, throw e; updates the StackTrace property of e. (sección The throw
       statement, párr. 5)
      Código correcto:
try
{
    _board.MovePlayer(player, destination);
}
catch (InvalidMoveException ex)
{
    _logger.Error($"Move failed. Player={player.Name}.", ex);
    throw;
}

      Código incorrecto:
try
{
    _board.MovePlayer(player, destination);
}
catch (InvalidMoveException ex)
{
    _logger.Error($"Move failed. Player={player.Name}.", ex);
    throw ex;
}


9.3.     Restricciones
9.3.1.    Regla: prohibido capturar o lanzar Exception genérica
    Regla: Prohibido lanzar directamente System.Exception u otro tipo genérico de excepción
base, o capturarlo en un bloque catch; siempre se usa el tipo más específico. Esta restricción
no impide heredar de Exception ni recibirla como parámetro innerException en el constructor
convencional de una excepción personalizada.
    Descripción: Las convenciones de código de .NET lo establecen así:
       Only catch exceptions that can be properly handled; avoid catching general exceptions.
       (Microsoft, 2025e, sección Language guidelines, párr. 4)
La regla de análisis CA1031 (Microsoft, 2026t) detecta un catch que recibe System.Exception o
System.SystemException, pero acepta como corrección relanzarla al final del bloque (sección
How to fix violations, párr. 1); por eso el código incorrecto de esta regla, que la relanza, solo se
detecta en la revisión de código.
Lanzarla lo detecta CA2201 (Microsoft, 2026u), que considera demasiado generales
System.Exception, System.ApplicationException y System.SystemException para dar
información suficiente a quien las recibe, y explica:
       If you throw a general exception type, such as Exception or SystemException, in a
       library or framework, it forces consumers to catch all exceptions, including unknown
       exceptions that they don’t know how to handle.
       Instead, either throw a more derived type that already exists in the framework, or
       create your own type that derives from Exception. (sección Rule description, apartado
       Don’t throw general exceptions, párrs. 1–2)

                                                69
Las excepciones genéricas ocultan problemas en tiempo de ejecución, obligan al llamador a
capturar también los errores que no sabe manejar y dificultan la depuración.
   Código correcto:
public void EstablishConnection()
{
    try
    {
        _database.Connect();
    }
    catch (TimeoutException ex)
    {
        _logger.Error("Database connection timed out.", ex);
        throw;
    }
}

   Código incorrecto:
public void EstablishConnection()
{
    try
    {
        _database.Connect();
    }
    catch (Exception ex)
    {
        _logger.Error("Database connection failed.", ex);
        throw;
    }
}


9.3.2.   Regla: preferir excepciones predefinidas
    Regla: Se usa una excepción predefinida cuando expresa correctamente el error. Para argumen-
tos nulos se usa ArgumentNullException; para argumentos inválidos, ArgumentException o una
derivada; y para una operación incompatible con el estado actual, InvalidOperationException.
Solo se crea una excepción personalizada cuando no existe una equivalente y el llamador necesita
tratar esa condición por separado (Microsoft, 2025a).
    Descripción: La guía de buenas prácticas de .NET lo establece así:

     Introduce a new exception class only when a predefined one doesn’t apply. (Microsoft,
     2025a, sección Use predefined exception types, párr. 1)

Sus ejemplos son los mismos de esta regla: InvalidOperationException cuando una operación
no corresponde al estado actual del objeto, y ArgumentException o una derivada cuando los
argumentos no son válidos (Microsoft, 2025a, sección Use predefined exception types, párrs. 2–3).
    Excepción: Un rechazo de negocio esperado, como unas credenciales inválidas, se comunica
con una excepción personalizada cuando debe cruzar un contrato de servicio WCF, porque el fallo
tipado (FaultException<T>) es el mecanismo que el contrato ofrece para que el cliente distinga
cada rechazo. Dentro del dominio, sin una frontera de red de por medio, sigue aplicándose la
regla general.
    Código correcto:
public void StartTurn(Player player)
{
    ArgumentNullException.ThrowIfNull(player);


                                               70
    if (!player.IsActive)
    {
        throw new InvalidOperationException("The player is not active.");
    }

    BeginTurn(player);
}

    Código incorrecto:
public void StartTurn(Player player)
{
    ArgumentNullException.ThrowIfNull(player);

    if (!player.IsActive)
    {
        throw new GameStateException("The player cannot start a turn.");
    }

    BeginTurn(player);
}


9.4.     Comprobación de Nulos
9.4.1.    Regla: referencias anulables y validación de argumentos
    Regla: El proyecto habilita referencias anulables con <Nullable>enable</Nullable>. Un
valor que puede ser nulo se declara con ?. Todo parámetro de tipo referencia no anulable
de un miembro public o protected, incluidos los constructores, se comprueba al inicio con
ArgumentNullException.ThrowIfNull, como exige la regla de análisis CA1062 (Microsoft, 2020a).
Los miembros private e internal no repiten la comprobación, porque solo los invoca código
que el análisis estático ya revisó. En un servicio WCF, un argumento nulo recibido del cliente se
responde con el fallo que declara el contrato y no con ArgumentNullException, que el cliente
no puede distinguir. Las comparaciones se expresan con is null o is not null, y se prohíbe
ocultar advertencias con el operador ! sin una garantía demostrable (Microsoft, 2026a, 2026f).
    Descripción: Las anotaciones de nulabilidad solo existen en tiempo de compilación. Un
miembro público puede invocarse desde otro ensamblado o desde un deserializador que no las
respeta, por lo que la comprobación en tiempo de ejecución es la única garantía; CA1062 hace
que esta regla se verifique al compilar en lugar de depender de la revisión de código. Sobre el
operador !, la guía de tipos de referencia anulables (Microsoft, 2026f) pide usarlo con moderación
y preferir una comprobación de nulo, reestructurar el código o anotar la API, porque:

       Each occurrence is a place the compiler can no longer protect you. (sección Override
       the warnings with !, párr. 2)

    Código correcto:
public Player GetPlayer(Guid playerId)
{
    return _players.SingleOrDefault(candidate => candidate.Id == playerId)
        ?? throw new KeyNotFoundException($"No player has the id {playerId}.");
}

public void StartTurn(Player player)
{
    ArgumentNullException.ThrowIfNull(player);
    _turnManager.Start(player);
}



                                                    71
    Código incorrecto:
public Player GetPlayer(Guid playerId)
{
    return _players.SingleOrDefault(candidate => candidate.Id == playerId)!;
}

public void StartTurn(Player player)
{
    if (player == null)
    {
        throw new ArgumentNullException(nameof(player));
    }

    _turnManager.Start(player);
}


9.4.2.   Regla: valor alternativo con ?? cuando una expresión puede ser nula
    Regla: Cuando una expresión puede ser null y existe un valor alternativo válido para ese
caso, el resultado se obtiene con el operador ?? en una sola expresión. Prohibido comparar la
expresión con null mediante el operador ternario ?: o un if solo para elegir entre ella y su
alternativa. Si no existe un valor alternativo válido, el caso nulo se trata como un error (Sección
9.3.2).
    Descripción: El operador ?? evalúa su operando izquierdo una sola vez y evalúa el derecho
únicamente cuando el izquierdo es null (Microsoft, 2026h). Esta regla precisa la Sección 4.5:
cuando la única condición es que el valor sea nulo, se usa ?? en lugar de ?:.
    Datos deserializados: Una propiedad de un objeto de transferencia que se deserializa desde
la red o desde un archivo se declara anulable (string?) cuando el emisor puede omitirla, porque
el deserializador asigna null aunque el tipo diga lo contrario. Prohibido aplicar ?? sobre una
propiedad declarada no anulable: el tipo afirmaría algo que el código no cree.
    Sin valor alternativo: Cuando no existe un valor alternativo y el caso nulo es un error, el
valor se obtiene con ?? throw en la misma instrucción que lo asigna o lo devuelve; la expresión
throw puede ser el operando derecho de ?? (Microsoft, 2026a). Prohibido guardarlo en una
variable anulable seguida de un if que solo lanza. A la izquierda de ?? va una variable, una
propiedad o una sola llamada. Si la línea queda larga, ?? throw pasa a la línea siguiente con un
nivel más de indentación (Sección 3.5).
    No aplica: Se conserva el if (x is null) cuando el caso nulo hace algo más que lanzar: sale
con return, salta con continue o break, crea el valor, escribe en la bitácora o prepara algo antes
de lanzar. Tampoco aplica a la validación de argumentos, que sigue con ThrowIfNull (Sección
9.4.1), ni a un resultado que ya dice si se encontró, como la propiedad IsFound de Lookup<T>,
un bool o TryGetValue.
    Verificación: La regla IDE0270 marca en la compilación la variable anulable seguida de un if
que solo lanza, tanto con is null como con == null (Microsoft, 2023i). La opción que comparte
con IDE0029 e IDE0030 lo describe así:

     Prefer null-coalescing expressions. (sección dotnet_style_coalesce_expression, va-
     lor true)

En cambio, IDE0029 e IDE0030 solo detectan el ternario escrito con != null o == null, no con
is null ni is not null, que es la forma que exige la Sección 9.4.1; ese caso se comprueba en la
revisión de código.
    Código correcto:



                                                72
public sealed class PlayerProfile
{
    public PlayerProfile(string accountName, string? nickname)
    {
        AccountName = accountName;
        Nickname = nickname;
    }

    public string AccountName { get; }

    public string? Nickname { get; }

    public string GetDisplayName()
    {
        return Nickname ?? AccountName;
    }
}

    Código incorrecto:
public sealed class PlayerProfile
{
    public PlayerProfile(string accountName, string? nickname)
    {
        AccountName = accountName;
        Nickname = nickname;
    }

    public string AccountName { get; }

    public string? Nickname { get; }

    public string GetDisplayName()
    {
        return Nickname is not null ? Nickname : AccountName;
    }
}

    Código correcto (sin valor alternativo):
public string GetSessionToken()
{
    return _session.Token
        ?? throw new InvalidOperationException("The session has no token.");
}

    Código incorrecto (sin valor alternativo):
public string GetSessionToken()
{
    string? token = _session.Token;
    if (token is null)
    {
        throw new InvalidOperationException("The session has no token.");
    }

    return token;
}



                                           73
9.4.3.    Regla: un método no devuelve null
     Regla: Ningún método ni operación de servicio devuelve null ni declara un tipo de retorno
anulable. Cuando lo buscado puede faltar, el método devuelve un tipo de resultado que dice si se
encontró, como Lookup<T> con su propiedad IsFound, o un valor bandera del tipo que devuelve:
el índice -1 o un texto vacío acompañado de una propiedad Has.... Un enum no lleva un miembro
None solo para decir que no hay resultado; para eso está Lookup<T>, y así cada enum tiene solo
los valores que la operación puede producir. Un valor anulable dentro de un método se resuelve
en seguida con ?? (Sección 9.4.2) o con is null, y nunca sale como resultado (Martin, 2008).
     Descripción: Un retorno anulable deja en cada llamador la obligación de comprobarlo, y un
olvido solo aparece como NullReferenceException cuando el programa ya se está ejecutando;
un tipo de resultado o un valor bandera muestra en la firma que el dato puede faltar.
     Excepción: Una propiedad que guarda un dato opcional conserva su tipo anulable, como
la fecha de fin de una partida que no ha terminado o la propiedad de un objeto de transferen-
cia que puede llegar sin valor (Sección 9.4.2). Un método de .NET que devuelve null, como
SingleOrDefault, se usa dentro del método y su resultado se resuelve ahí mismo.
     Código correcto:
public Lookup<Player> FindPlayer(Guid playerId)
{
    Player? player = _players.SingleOrDefault(candidate => candidate.Id == playerId);
    return Lookup.FromNullable(player, $"PlayerId={playerId}");
}

public Lookup<MoveRejection> FindRejection(BoardCoordinates target)
{
    if (_board.IsOccupied(target))
    {
        return Lookup.Found(MoveRejection.SquareOccupied);
    }

    return Lookup.Missing<MoveRejection>($"Target={target}");
}

    Código incorrecto:
public Player? FindPlayer(Guid playerId)
{
    return _players.SingleOrDefault(candidate => candidate.Id == playerId);
}

public MoveRejection? FindRejection(BoardCoordinates target)
{
    if (_board.IsOccupied(target))
    {
        return MoveRejection.SquareOccupied;
    }

    return null;
}


9.4.4.    Regla: leer un diccionario que puede no tener la clave
    Regla: Cuando una clave puede faltar y su valor es de tipo referencia, se lee con
GetValueOrDefault. Si que falte es un error, se lanza en la misma instrucción con
GetValueOrDefault(clave) ?? throw (Sección 9.4.2); si existe un valor alternativo, se
usa ??; si el caso nulo sale, salta o crea el valor, se guarda en una variable anulable que se revisa
en seguida con if (x is null). Cuando el valor es de tipo valor, se lee con TryGetValue y su
resultado se guarda primero en una variable bool con nombre (Sección 2.1.4); si existe un valor


                                                    74
alternativo, se usa GetValueOrDefault(clave, alternativa). Prohibido comprobar la clave
con ContainsKey y leerla después con el indexador (Microsoft, 2026n).
    Descripción: GetValueOrDefault y TryGetValue buscan la clave una sola vez, mientras que
ContainsKey seguido del indexador la busca dos veces, porque la implementación del indexador
ya llama a ContainsKey (Microsoft, 2026n, sección Rule description, párr. 1). Por eso la regla
CA1854 pide:

       Replace the IDictionary.ContainsKey invocation and element access with a call to the
       IDictionary.TryGetValue method. (Microsoft, 2026n, sección How to fix violations,
       párr. 1)

Con un valor de tipo valor, GetValueOrDefault sin alternativa devuelve default(T), como un 0,
que se confunde con un dato real. Con un tipo referencia, is null conserva el seguimiento de
nulos del compilador, que se pierde si el bool de TryGetValue se guarda aparte.
   Excepción: Se conserva el out de los métodos de .NET que lo necesitan: int.TryParse
sobre un texto que puede venir mal formado y el TryGetValue de una colección que no ofrece
GetValueOrDefault, como un IDictionary que no es IReadOnlyDictionary.
   Código correcto:
public Player GetSeatedPlayer(int seatNumber)
{
    return _playersBySeat.GetValueOrDefault(seatNumber)
        ?? throw new KeyNotFoundException($"No player sits in seat {seatNumber}.");
}

public bool HasWallsLeft(int turnOrder)
{
    bool isKnownPlayer = _wallsLeftByTurnOrder.TryGetValue(turnOrder, out int wallsLeft);
    if (!isKnownPlayer)
    {
        throw new KeyNotFoundException($"No player has the turn order {turnOrder}.");
    }

    return wallsLeft > 0;
}

    Código incorrecto:
public Player GetSeatedPlayer(int seatNumber)
{
    if (!_playersBySeat.ContainsKey(seatNumber))
    {
        throw new KeyNotFoundException($"No player sits in seat {seatNumber}.");
    }

    return _playersBySeat[seatNumber];
}

public bool HasWallsLeft(int turnOrder)
{
    int wallsLeft = _wallsLeftByTurnOrder.GetValueOrDefault(turnOrder);
    return wallsLeft > 0;
}



9.5.     Liberación de Recursos
9.5.1.    Regla: la clase dueña de un recurso lo libera
    Regla: Todo objeto IDisposable creado y usado dentro de un mismo método se declara
con using. Una clase que crea un objeto IDisposable y lo guarda en un campo es su dueña:
implementa IDisposable y lo libera en su Dispose. Una dependencia recibida por constructor
(Sección 10) no se libera, porque la clase no es su dueña (Microsoft, 2025g).
    Descripción: La guía de Dispose lo establece así:


                                                    75
      If your class owns an instance of another type that implements IDisposable, the
      containing class itself should also implement IDisposable. (Microsoft, 2025g, sección
      Cascade dispose calls, párr. 1)

Por lo general, la clase que crea el objeto y lo guarda como miembro es la responsable de liberarlo
(Microsoft, 2025g, sección Cascade dispose calls, párr. 1). Para la clase que solo lo recibe, la
misma guía establece:

      If your class has an IDisposable field or property but doesn’t own it, then the class
      doesn’t need to implement IDisposable. (Microsoft, 2025g, sección Cascade dispose
      calls, párr. 2)

    Código correcto:
public sealed class ReplayRecorder : IDisposable
{
    private readonly FileStream _replayFile;

    public ReplayRecorder(string replayPath)
    {
        _replayFile = File.Create(replayPath);
    }

    public void Dispose()
    {
        _replayFile.Dispose();
    }
}

    Código incorrecto:
public sealed class ReplayRecorder
{
    private readonly FileStream _replayFile;

    public ReplayRecorder(string replayPath)
    {
        _replayFile = File.Create(replayPath);
    }
}


9.5.2.   Regla: cerrar un canal WCF con Close y Abort
   Regla: Un canal o cliente WCF no se libera con using ni con una llamada directa a Close
dentro de Dispose. Se llama a Close dentro de un try y, si falla con CommunicationException
o TimeoutException, se llama a Abort.
   Descripción: La muestra de WCF que documenta este problema lo resume así:

     The using statement causes exceptions when the network connection is not robust.
     (Microsoft, 2018, párr. 1)

El Dispose que llama using es lo mismo que Close, y por eso un Close directo en Dispose tiene
el mismo problema:

     This is the same as Close(), which may throw exceptions when a network error occurs.
     (Microsoft, 2018, párr. 4)



                                                76
Dentro del bloque finally que genera using, esa excepción oculta la que se lanzó en el cuerpo y
omite el código que sigue; Abort libera el canal sin intentar comunicarse con el servidor (Microsoft,
2018).
   Código correcto:
public void Dispose()
{
    try
    {
        _channel.Close();
    }
    catch (CommunicationException)
    {
        _channel.Abort();
    }
    catch (TimeoutException)
    {
        _channel.Abort();
    }
}

    Código incorrecto:
public void Dispose()
{
    _channel.Close();
}


9.6.     Diseño de Excepciones Propias
9.6.1.    Regla: constructores de una excepción propia
    Regla: Una excepción propia hereda de Exception, se declara sealed, termina en Exception
(Sección 2.14.1), fija su mensaje en inglés dentro del constructor y expone sus datos mediante
propiedades de solo lectura. Si no lleva datos, declara los tres constructores estándar que exige la
regla de análisis CA1032 (Microsoft, 2016). Si lleva datos obligatorios, declara solo los constructores
que los reciben.
    Descripción: Un constructor sin parámetros dejaría una excepción con datos sin asignar,
lo que contradice la Sección 2.6.3. Como la clase es sealed, ninguna clase derivada necesita los
constructores restantes.
    Código correcto:
public sealed class TileOccupiedException : Exception
{
    public TileOccupiedException(Tile tile)
        : base($"The tile is already occupied. Row={tile.Row} Column={tile.Column}")
    {
        Tile = tile;
    }

    public Tile Tile { get; }
}

    Código incorrecto:
public class TileOccupiedException : Exception
{
    public TileOccupiedException()


                                                  77
    {
    }

    public Tile? Tile { get; set; }
}


9.6.2.     Regla: un rechazo cruza el contrato como falla tipada
    Regla: Una operación de servicio devuelve solo su resultado de éxito, y una operación sin
resultado es void, nunca bool. Un rechazo no viaja como un código dentro de la respuesta: se
declara con [FaultContract] y se envía como FaultException<T>, cuyo detalle es una clase de
datos terminada en Fault. Los motivos parecidos se agrupan en una sola falla, con un enum que
dice el motivo (Microsoft, 2017).
    Descripción: La guía de fallas de WCF (Microsoft, 2017) explica que un método de servicio
comunica sus errores con mensajes de falla SOAP, que forman un contrato de fallas que el cliente
usa, y lo recomienda así:

        It is strongly recommended that service operations declare their faults by using the
        FaultContractAttribute attribute to formally specify all SOAP faults that a client
        can expect to receive in the normal course of an operation. (sección Error Handling
        Overview, párr. 4)

El cliente recibe la falla como excepción (Microsoft, 2017, sección Error Handling Overview, párr.
7), y una sola falla general puede describir todos los errores de un servicio, como la MathFault de
una calculadora (Microsoft, 2017, sección Map Exceptions to SOAP Faults, párr. 1). Un código
dentro de la respuesta, o un bool que no dice qué pasó, obliga al cliente a revisar cada respuesta
y deja pasar en silencio el caso que olvide.
    Excepción: Se conserva un enum de respuesta que distingue entre resultados de éxito y no
entre rechazos, como el que dice si una solicitud de amistad se envió o si la amistad ya empezó.
Una falla cuyo motivo no debe revelarse no se agrupa con las demás: la de credenciales inválidas
no dice si la cuenta existe (Sección 9.3.2).
    Código correcto:
    Archivo IRoomService.cs:
[ServiceContract]
public interface IRoomService
{
    [OperationContract]
    [FaultContract(typeof(RoomRejectedFault))]
    JoinedRoom JoinRoom(string roomCode);

    [OperationContract]
    [FaultContract(typeof(RoomRejectedFault))]
    void LeaveRoom(string roomCode);
}

    Archivo RoomRejectedFault.cs:
[DataContract]
public sealed class RoomRejectedFault
{
    [DataMember]
    public RoomRejectionReason Reason { get; set; }
}

    Archivo RoomRejectionReason.cs:


                                                78
public enum RoomRejectionReason
{
    RoomNotFound,
    RoomFull,
    PlayerBanned,
    NotInRoom,
}

    Código incorrecto:
    Archivo IRoomService.cs:
[ServiceContract]
public interface IRoomService
{
    [OperationContract]
    JoinAttempt JoinRoom(string roomCode);

    [OperationContract]
    bool LeaveRoom(string roomCode);
}

    Archivo JoinAttempt.cs:
[DataContract]
public sealed class JoinAttempt
{
    [DataMember]
    public JoinAttemptCode Code { get; set; }

    [DataMember]
    public string? RoomCode { get; set; }
}

    Archivo JoinAttemptCode.cs:
public enum JoinAttemptCode
{
    Joined,
    RoomNotFound,
    RoomFull,
    PlayerBanned,
}


9.7.     Código asíncrono
9.7.1.    Regla: un manejador async void no deja escapar excepciones
   Regla: async void se usa únicamente en manejadores de eventos. Todo su cuerpo queda
dentro de un try que captura cada excepción que la operación puede lanzar y la maneja según la
Sección 11.1.
   Descripción: Cleary (2013) limita async void a un solo uso:

       Void-returning async methods have a specific purpose: to make asynchronous event
       handlers possible. (sección Avoid Async Void, párr. 2)

Por eso el manejador atrapa todo en su cuerpo: sin una Task donde guardar la excepción, ningún
catch del llamador la recibe.



                                             79
      With async void methods, there is no Task object, so any exceptions thrown out of
      an async void method will be raised directly on the SynchronizationContext that was
      active when the async void method started. (Cleary, 2013, sección Avoid Async Void,
      párr. 3)

    Código correcto:
private async void HandleRollClick(object? sender, EventArgs e)
{
    try
    {
        await Task.Run(_dice.Roll);
    }
    catch (TimeoutException ex)
    {
        _logger.Warn("The dice roll did not finish in time.", ex);
        ShowRetryNotice();
    }
}

    Código incorrecto:
private async void HandleRollClick(object? sender, EventArgs e)
{
    await Task.Run(_dice.Roll);
}


9.7.2.   Regla: contratos e interfaces sin Task
    Regla: Un contrato de servicio y una interfaz propia no exponen Task ni Task<T>: cada
operación devuelve el tipo de su resultado o void. La ejecución en otro hilo queda dentro de la
implementación o en el llamador, que envuelve la llamada con Task.Run cuando no debe bloquear
la interfaz gráfica.
    Descripción: Un contrato dice qué se pide y qué se obtiene; Task dice además cómo se
ejecuta, y obliga a todas las implementaciones y a todos los llamadores a seguir esa técnica. Esta
regla se aparta de la recomendación de usar código asíncrono «de principio a fin» (Cleary, 2013):
una llamada envuelta en Task.Run ocupa un hilo mientras espera, un costo que en un cliente de
escritorio con pocas llamadas a la vez no se nota.
    Excepción: Los métodos que impone .NET, como ExecuteAsync de BackgroundService o
StartAsync y StopAsync de IHostedService, conservan su Task (Sección 2.14.4). Un método
de un view model que espera una llamada al servidor devuelve Task, y si lo invoca un evento se
sigue la Sección 9.7.1.
    Código correcto:
    Archivo IMatchService.cs:
public interface IMatchService
{
    MoveOutcome SubmitMove(ChosenMove chosenMove);
}

    Archivo MatchViewModel.cs:
public sealed class MatchViewModel
{
    private readonly IMatchService _matches;

   public MatchViewModel(IMatchService matches)
   {
       ArgumentNullException.ThrowIfNull(matches);


                                                     80
         _matches = matches;
    }

    public bool IsGameOver { get; private set; }

    public async Task SubmitMove(ChosenMove chosenMove)
    {
        ArgumentNullException.ThrowIfNull(chosenMove);
        MoveOutcome outcome = await Task.Run(() => _matches.SubmitMove(chosenMove));
        IsGameOver = outcome.IsGameOver;
    }
}

    Código incorrecto:
    Archivo IMatchService.cs:
public interface IMatchService
{
    Task<MoveOutcome> SubmitMove(ChosenMove chosenMove);
}

    Archivo MatchViewModel.cs:
public sealed class MatchViewModel
{
    private readonly IMatchService _matches;

    public MatchViewModel(IMatchService matches)
    {
        ArgumentNullException.ThrowIfNull(matches);
        _matches = matches;
    }

    public bool IsGameOver { get; private set; }

    public async Task SubmitMove(ChosenMove chosenMove)
    {
        ArgumentNullException.ThrowIfNull(chosenMove);
        MoveOutcome outcome = await _matches.SubmitMove(chosenMove);
        IsGameOver = outcome.IsGameOver;
    }
}


9.7.3.     Regla: un bloqueo usa el tipo Lock
    Regla: El estado que comparten varios hilos se protege con un campo dedicado del ti-
po System.Threading.Lock, declarado como private readonly Lock _nombreLock = new();.
Prohibido bloquear sobre this, un Type o una cadena (Microsoft, 2026v), y sobre un object
creado solo para bloquear.
    Descripción: Desde .NET 9 y C# 13, la guía de la instrucción lock recomienda bloquear
sobre una instancia dedicada del tipo Lock, que da mejor rendimiento que un object (Microsoft,
2026v). La misma guía señala qué instancias no deben servir para bloquear:

        In particular, avoid using the following instances as lock objects: (sección Guidelines,
        párr. 1)

Enseguida enumera this, las instancias de Type y las cadenas, porque código ajeno a la clase
puede bloquear sobre ellas. Ninguna regla del compilador exige el tipo Lock, así que se revisa en
la revisión de código.
    Código correcto:

                                                    81
public sealed class RoomRegistry
{
    private readonly Lock _roomsLock = new();
    private readonly Dictionary<string, Room> _roomsByCode = [];

    public void Register(Room room)
    {
        ArgumentNullException.ThrowIfNull(room);
        lock (_roomsLock)
        {
            _roomsByCode[room.Code] = room;
        }
    }
}

    Código incorrecto:
public sealed class RoomRegistry
{
    private readonly object _roomsLock = new();
    private readonly Dictionary<string, Room> _roomsByCode = [];

    public void Register(Room room)
    {
        ArgumentNullException.ThrowIfNull(room);
        lock (_roomsLock)
        {
            _roomsByCode[room.Code] = room;
        }
    }
}
```
