---
tipo: estandar-texto
seccion: 3
verificado: 2027-01-02 (copia literal de pdftotext del PDF v2.8; ver [[estandar-v2.8]])
---
# 3. Estilo de Codificación

> **No se modifica.** Es el texto del estándar v2.8, la versión final ([[estandar-v2.8]]). Si el código no coincide, cambia el código.

```text
3.     Estilo de Codificación
3.1.     Indentación
3.1.1.    Regla: cuatro espacios por nivel
   Regla: Se adopta la configuración predeterminada de formato de C#: cada nivel de indentación
usa cuatro espacios, el ancho de tabulación es cuatro y no se insertan caracteres de tabulación.
La configuración equivalente es indent_style = space, indent_size = 4 y tab_width = 4
(Microsoft, 2025e).
   Descripción: Las convenciones de código de la documentación de .NET (Microsoft, 2025e),
que la propia página ofrece para adoptarse tal cual o adaptarse a cada equipo, lo fijan así:

       Use four spaces for indentation. Don’t use tab characters. (sección Style guidelines,
       párr. 2)

La misma página pide conservar la configuración predeterminada del editor, que indenta con
cuatro caracteres y guarda los tabuladores como espacios (Microsoft, 2025e, sección Layout
conventions, párr. 2).
   Código correcto:
public int RollDice()
{
    const int MinimumFaceValue = 1;
    const int MaximumFaceValue = 6;
    const int ExclusiveMaximumFaceValue = MaximumFaceValue + 1;
    int faceValue = Random.Shared.Next(MinimumFaceValue, ExclusiveMaximumFaceValue);

     if (faceValue == MaximumFaceValue)
     {
         return faceValue + BonusRoll();
     }

     return faceValue;
}

     Código incorrecto:
public int RollDice()
{
  const int MinimumFaceValue = 1;
  const int MaximumFaceValue = 6;
  const int ExclusiveMaximumFaceValue = MaximumFaceValue + 1;
  int faceValue = Random.Shared.Next(MinimumFaceValue, ExclusiveMaximumFaceValue);


                                                37
    if (faceValue == MaximumFaceValue)
    {
        return faceValue + BonusRoll();
    }

    return faceValue;
}


3.2.     Espaciado
3.2.1.    Regla: espacio entre palabra reservada y paréntesis, y línea en blanco entre
          miembros
    Regla: Un espacio entre palabra reservada (if, for, while, switch) y su paréntesis, y
alrededor de cada operador binario. Una línea en blanco entre métodos o propiedades consecutivos
(Microsoft, 2025e). Un campo que ocupa más de una línea lleva una línea en blanco antes y
después, porque se lee como un bloque; los campos de una sola línea del mismo grupo van juntos.
    Código correcto:
public sealed class ScoreBoard
{
    private int _totalScore;

     public void AddPoints(int points)
     {
         if (points > 0)
         {
             _totalScore = _totalScore + points;
         }
     }

     public int GetTotalScore()
     {
         return _totalScore;
     }
}

     Código incorrecto:
public sealed class ScoreBoard
{
    private int _totalScore;
    public void AddPoints(int points)
    {
        if(points>0)
        {
            _totalScore=_totalScore+points;
        }
    }
    public int GetTotalScore()
    {
        return _totalScore;
    }
}

     Código correcto (campo de varias líneas):



                                              38
private static readonly TimeSpan TurnLimit = TimeSpan.FromSeconds(TurnLimitSeconds);
private static readonly TimeSpan ReconnectGrace = TimeSpan.FromSeconds(ReconnectGraceSeconds);

private static readonly DateTime SeasonStart =
    new(SeasonStartYear, SeasonStartMonth, SeasonStartDay, 0, 0, 0, DateTimeKind.Utc);

private int _totalScore;

    Código incorrecto (campo de varias líneas):
private static readonly TimeSpan TurnLimit = TimeSpan.FromSeconds(TurnLimitSeconds);

private static readonly TimeSpan ReconnectGrace = TimeSpan.FromSeconds(ReconnectGraceSeconds);
private static readonly DateTime SeasonStart =
    new(SeasonStartYear, SeasonStartMonth, SeasonStartDay, 0, 0, 0, DateTimeKind.Utc);
private int _totalScore;



3.2.2.    Regla: paréntesis que agrupan una operación
    Regla: Los paréntesis que agrupan una operación aritmética, de desplazamiento o de bits
dentro de otra se conservan aunque la precedencia no los exija, como en a + (b * c) o (flags
<< 2) | mask. Se quitan los que no aclaran nada, como los que rodean toda la expresión o un
solo valor (Microsoft, 2020b).
    Descripción: Es el estilo predeterminado de .NET. Las tres opciones de paréntesis para
operadores binarios tienen como valor predeterminado aclarar la precedencia (Microsoft, 2020b):

       Prefer parentheses to clarify arithmetic operator precedence (sección dotnet_style_
       parentheses_in_arithmetic_binary_operators, valor always_for_clarity)

La regla IDE0047 marca los paréntesis que no hacen falta, como (a + b) cuando está sola, y no
marca los que agrupan una operación dentro de otra.
   Código correcto:
int totalScore = basePoints + (bonusPoints * Multiplier);
return totalScore;

    Código incorrecto:
int totalScore = (basePoints + bonusPoints * Multiplier);
return totalScore;


3.3.     Posición de las Llaves
3.3.1.    Regla: estilo Allman
    Regla: Llave de apertura y cierre en su propia línea, alineadas con el bloque que delimitan.
Prohibido que else, catch o finally compartan línea con la llave anterior. La misma disposición
aplica a los inicializadores de objetos y colecciones: new y el tipo en una línea y la llave de apertura
en la siguiente (Microsoft, 2025e).
    Descripción: Las convenciones de código de .NET (Microsoft, 2025e) lo establecen así:

       Use the “Allman” style for braces: open and closing brace its own new line. (sección
       Style guidelines, párr. 6)

La misma guía alinea las llaves con el nivel de indentación actual (Microsoft, 2025e, sección
Style guidelines, párr. 6). Como la llave de cierre queda sola en su línea, un else, un catch o un
finally no puede compartirla.
    Código correcto:


                                                    39
if (player.IsActive)
{
    ExecuteTurn(player);
}
else
{
    SkipTurn(player);
}

var settings = new MatchSettings
{
    PlayerCount = MaximumPlayers,
    TurnSeconds = DefaultTurnSeconds,
};

   Código incorrecto:
if (player.IsActive) {
    ExecuteTurn(player);
} else {
    SkipTurn(player);
}

var settings = new MatchSettings {
    PlayerCount = MaximumPlayers,
    TurnSeconds = DefaultTurnSeconds,
};

    Coma final: En una lista de varias líneas, como un inicializador, una expresión de colección,
un enum o un switch como expresión, cada elemento termina con coma, también el último. Así,
agregar, quitar o reordenar un elemento cambia una sola línea. Ningún analizador de .NET lo
exige, así que se revisa en la revisión de código.
    Código correcto (coma final):
public enum TurnState
{
    WaitingForRoll,
    Moving,
    Finished,
}

   Código incorrecto (coma final):
public enum TurnState
{
    WaitingForRoll,
    Moving,
    Finished
}


3.4.     Uso de var
3.4.1.    Regla: solo cuando el tipo es evidente
    Regla: Se usa var solo cuando el tipo es evidente en el lado derecho de la asignación. El tipo
es evidente únicamente en estos casos:

       una construcción con new y el nombre del tipo, con argumentos o con inicializador;

                                               40
      una conversión explícita (T)expresion o el operador as T;

      una llamada a un método estático que devuelve el mismo tipo que lo declara, como
      Board.Create(...), que devuelve Board;

      una llamada a un método que se llama To seguido del nombre exacto del tipo que devuel-
      ve, cuando la llamada lleva delante su objeto o su tipo, como MatchmakingTranslator.
      ToMatchFoundNotification(match), que devuelve MatchFoundNotification.

    En cualquier otro caso se escribe el tipo explícito: tipos integrados (int, string, bool y sus
arreglos), aunque se construyan con new, y llamadas a métodos cuyo tipo de retorno no aparece
en la expresión. Esta definición coincide con la que aplican las reglas IDE0007 e IDE0008 con
la opción csharp_style_var_when_type_is_apparent, de modo que la compilación la verifica
(Microsoft, 2022c).
    Descripción: IDE0007 exige var e IDE0008 exige el tipo explícito, y tres opciones deciden
cuál aplica (Microsoft, 2022c): csharp_style_var_for_built_in_types en false deja explícitos
los tipos integrados, csharp_style_var_when_type_is_apparent en true pide var cuando el
tipo ya aparece en el lado derecho, y csharp_style_var_elsewhere en false cubre el resto:
      Prefer explicit type over var in all cases, unless overridden by another code style rule
      (sección csharp_style_var_elsewhere, valor false)
    Código correcto:
var player = new Player("Alice");
var board = Board.Create(BoardSize);
var human = participant as HumanPlayer;
var notification = MatchmakingTranslator.ToMatchFoundNotification(match);
int remainingTurns = CalculateRemainingTurns();
string[] playerNames = new string[MaximumPlayers];

    Código incorrecto:
Player player = new Player("Alice");
Board board = Board.Create(BoardSize);
MatchFoundNotification notification = MatchmakingTranslator.ToMatchFoundNotification(match);
var remainingTurns = CalculateRemainingTurns();
var playerNames = new string[MaximumPlayers];

    Tipo escrito a la izquierda: Cuando el tipo ya está escrito a la izquierda en la misma
declaración, el objeto se construye con new(...) para no repetir el tipo. Aplica a un campo, a una
propiedad y a un elemento de una colección declarada con su tipo. Una variable local sigue con
var x = new Tipo(...), como pide esta regla. Cuando la instrucción no muestra el tipo, como
en un return o al asignar una propiedad declarada en otra parte, se escribe new Tipo(...). Una
colección se crea con [], no con new() (Sección 3.4.2). La compilación lo verifica con IDE0090
(Microsoft, 2020e):
      Prefer target-typed new expressions when created type is apparent (sección
      csharp_style_implicit_object_creation_when_type_is_apparent, valor true)
    Código correcto (tipo escrito a la izquierda):
private readonly Player _host = new("Alice");

public MatchFormat CreateFormat(bool classicMode)
{
    return new MatchFormat(classicMode, ClockMinutes);
}

    Código incorrecto (tipo escrito a la izquierda):

                                                    41
private readonly Player _host = new Player("Alice");

public MatchFormat CreateFormat(bool classicMode)
{
    return new(classicMode, ClockMinutes);
}


3.4.2.   Regla: expresión de colección para crear una colección
    Regla: Una colección vacía se crea con la expresión de colección [] y una con elementos
conocidos, con [a, b]; prohibido crearlas con new y el tipo, como new List<T>(), new(), new
Dictionary<TKey, TValue>() o el inicializador new List<T>{ a }. Lo mismo vale para un
arreglo: uno vacío se crea con [] y no con Array.Empty<T>(), y uno con elementos conocidos, con
[a, b] y no con new[] { a, b }. El tipo queda escrito donde se declara el campo, la propiedad,
el parámetro o el valor de retorno; en una variable local se escribe el tipo explícito, porque var
no puede deducir el tipo de una expresión de colección (Microsoft, 2026l).
    Descripción: Las convenciones de código de .NET lo establecen así:

      Use collection expressions to initialize all collection types. (Microsoft, 2025e, sección
      Arrays and collections, párr. 1)

La guía de la característica la presenta como una sintaxis breve que se asigna a muchos tipos
de colección (Microsoft, 2026l, párr. 1), y el compilador elige la forma más eficiente de crearla;
por ejemplo, puede realizar [] como Array.Empty<T>() cuando el destino no se modifica des-
pués (Microsoft, 2026l, sección Conversions, párr. 15). Además, evita repetir tipos largos como
Dictionary<int, List<Player» sin cambiar el comportamiento: con destino List<T>, el compi-
lador genera lo mismo que con new List<T>(). La regla IDE0028 la sugiere en la compilación:
con su opción predeterminada prefiere la expresión de colección aunque los tipos solo coincidan
de forma laxa, y su ejemplo marca como infracción new List<int>() { 1, 2, 3 } (Microsoft,
2025i, secciones Options y Examples).
    Excepción: Un diccionario con elementos se crea con su inicializador, new Dictionary<TKey,
TValue>{ [clave] = valor }, porque la expresión de colección solo admite el diccionario vacío.
Una colección que se crea con argumentos que no son sus elementos, como la capacidad inicial o un
comparador, conserva new: new List<T>(capacidad) o new HashSet<string>(StringComparer.
Ordinal); esos argumentos se pasan al construirla, no después. Un arreglo creado con su tamaño,
new T[n], también conserva new. Para materializar una consulta con [.. consulta] se sigue la
Sección 5.3.1.
    Código correcto:
private readonly Dictionary<int, List<Player>> _playersByTeam = [];

List<Card> drawnCards = [];
List<BoardCoordinates> openingSquares = [startSquare, goalSquare];
Wall[] noWalls = [];
var pawnPositions = new List<BoardCoordinates>(PlayerCount);
var playersByTurn = new Dictionary<int, Player>
{
    [FirstTurn] = firstPlayer,
    [SecondTurn] = secondPlayer,
};

    Código incorrecto:
private readonly Dictionary<int, List<Player>> _playersByTeam = new Dictionary<int, List<Player>>();

var drawnCards = new List<Card>();
var openingSquares = new List<BoardCoordinates> { startSquare, goalSquare };
Wall[] noWalls = Array.Empty<Wall>();



                                                    42
var pawnPositions = new List<BoardCoordinates>();
pawnPositions.Capacity = PlayerCount;
var playersByTurn = new Dictionary<int, Player>();
playersByTurn.Add(FirstTurn, firstPlayer);
playersByTurn.Add(SecondTurn, secondPlayer);



3.5.     División de Líneas
3.5.1.    Regla: cómo continuar una instrucción en varias líneas
   Regla: El estándar no fija una longitud máxima de línea. Cuando una instrucción se divide
en varias líneas para que se lea mejor, se siguen estas convenciones:

       un operador binario (&&, ||, ??, +) se coloca al inicio de la línea de continuación, no al final
       de la anterior;

       en una cadena de llamadas, cada .Metodo() va en su propia línea;

       si los argumentos de una llamada se dividen, la línea termina en el paréntesis de apertura y
       cada argumento va en su propia línea;

       la llamada : base(...) o : this(...) va en su propia línea, debajo de la firma del
       constructor;

       cada línea de continuación lleva un nivel más de indentación que la línea donde empieza la
       instrucción.

    La opción dotnet_style_operator_placement_when_wrapping = beginning_of_line apli-
ca la primera convención en el editor (Microsoft, 2025e).
    Descripción: Las convenciones de código de .NET (Microsoft, 2025e) respaldan la primera y
la última de estas convenciones:

       Line breaks should occur before binary operators, if necessary. (sección Style guidelines,
       párr. 7)

Una línea de continuación que el editor no indenta por sí solo se indenta un nivel, cuatro espacios
(Microsoft, 2025e, sección Layout conventions, párr. 5).
   Código correcto:
bool canMove = player.IsActive
    && board.IsInside(target)
    && !board.IsOccupied(target);

builder.Property(piece => piece.Kind)
    .HasMaxLength(KindLength)
    .IsUnicode(false);

throw Reject(
    new MoveLog(MoveResult.Blocked, attempt, player.PlayerId),
    MoveRejection.Blocked);

    Código incorrecto:
bool canMove = player.IsActive &&
    board.IsInside(target) &&
    !board.IsOccupied(target);

builder.Property(piece => piece.Kind).HasMaxLength(KindLength)
    .IsUnicode(false);


                                                     43
throw Reject(new MoveLog(MoveResult.Blocked, attempt,
    player.PlayerId), MoveRejection.Blocked);


3.6.     Atributos
3.6.1.    Regla: un atributo por línea, encima del elemento
    Regla: Cada atributo se escribe entre sus propios corchetes y en su propia línea, encima del
elemento al que se aplica. No se agrupan varios atributos en unos mismos corchetes ni se escribe
el atributo en la misma línea que la declaración (Microsoft, 2025e).
    Código correcto:
[DataContract]
public sealed class PieceMove
{
    [DataMember]
    public int PieceId { get; set; }
}

   Código incorrecto:
[DataContract] public sealed class PieceMove
{
    [DataMember, Required]
    public int PieceId { get; set; }
}


3.7.     Controles de Gum
3.7.1.    Regla: inicializador de objeto al crear un control de Gum
    Regla: Un control de Gum que se crea con new, como StackPanel, Panel, Label o Button,
se declara con var (Sección 3.4) y recibe en un inicializador de objeto las propiedades cuyo valor
se conoce al crearlo: tamaño, unidades, posición, separación y texto. Prohibido construirlo vacío
y asignarle esas propiedades una por una en las instrucciones siguientes (Microsoft, 2026k). Con
dotnet_style_object_initializer = true:warning, la regla IDE0017 señala en la compilación
las asignaciones escritas justo después de la construcción (Microsoft, 2023g).
    Descripción: La guía de C# (Microsoft, 2026k) presenta el inicializador de objeto como
la forma de asignar los campos y las propiedades al crear el objeto, sin llamar al constructor
y asignar después (sección Object initializers, párr. 1). Las convenciones de código de .NET lo
piden así, junto a un contraejemplo que crea el mismo objeto vacío y lo asigna línea por línea:
       Use object initializers to simplify object creation, as shown in the following example.
       (Microsoft, 2025e, sección new operator, párr. 3)
El inicializador reúne en un solo bloque cómo es el control al aparecer. Después de él van las
llamadas a métodos (AddChild, SetBinding, Anchor, Dock) y las suscripciones a eventos, que un
inicializador no admite, y las propiedades del objeto Visual del control, que no se anidan en el
inicializador.
    Excepción: Anchor reescribe la posición del control y Dock reescribe su posición y su tamaño,
por lo que una propiedad que deba quedar sobre el anclaje, como el desplazamiento X de un control
anclado a la izquierda, se asigna después de la llamada. Un control que devuelve un método de
fábrica ya está creado: sus propiedades se asignan después de la llamada y su declaración sigue la
Sección 3.4.
    Código correcto:

                                                 44
var menuStackPanel = new StackPanel
{
    Width = MenuWidth,
    WidthUnits = DimensionUnitType.Absolute,
    Spacing = ButtonSpacing,
};
menuStackPanel.Anchor(Anchor.Left);
menuStackPanel.X = MenuX;

var playButton = new Button
{
    Text = Strings.PlayButton,
    Width = ButtonWidth,
    Height = ButtonHeight,
};
playButton.Click += HandleClick;
menuStackPanel.AddChild(playButton);

     Código incorrecto:
var menuStackPanel = new StackPanel();
menuStackPanel.Width = MenuWidth;
menuStackPanel.WidthUnits = DimensionUnitType.Absolute;
menuStackPanel.Spacing = ButtonSpacing;
menuStackPanel.Anchor(Anchor.Left);
menuStackPanel.X = MenuX;

var playButton = new Button();
playButton.Text = Strings.PlayButton;
playButton.Width = ButtonWidth;
playButton.Height = ButtonHeight;
playButton.Click += HandleClick;
menuStackPanel.AddChild(playButton);
```
