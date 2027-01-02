---
tipo: estandar-texto
seccion: 6
verificado: 2027-01-02 (copia literal de pdftotext del PDF v2.8; ver [[estandar-v2.8]])
---
# 6. Estructura de Archivos

> **No se modifica.** Es el texto del estándar v2.8, la versión final ([[estandar-v2.8]]). Si el código no coincide, cambia el código.

```text
6.     Estructura de Archivos
6.1.    Regla: un tipo de nivel superior por archivo
   Regla: Cada archivo contiene exactamente un tipo de nivel superior: clase, interfaz, record,
struct, enum o delegate. El nombre del archivo coincide con el del tipo; en un tipo genérico
se omiten los parámetros de tipo, de modo que ServiceChannel<TContract> se guarda en
ServiceChannel.cs (McConnell, 2004).
   Tipos anidados: Prohibido declarar un tipo anidado visible fuera de la clase que lo contiene
(public, internal o protected); un tipo que otras clases usan se declara en su propio archivo.
Se permite un tipo anidado private que solo sirve a la clase que lo contiene. La regla CA1034
(Microsoft, 2026s) explica que un tipo anidado sirve para encapsular detalles privados de la
implementación de la clase que lo contiene, y concluye:

       Used for this purpose, nested types should not be externally visible. (sección Rule
       description, párr. 1)

Para agrupar tipos o evitar choques de nombres, la misma regla pide usar espacios de nombres
(Microsoft, 2026s, sección Rule description, párr. 2). El analizador solo detecta un tipo anidado
public dentro de un tipo public y exime los protected y las enumeraciones (Microsoft, 2026s,
sección Cause); los demás casos se comprueban en la revisión de código. Al prohibir también los
anidados protected, este estándar se aparta de CA1034, que los admite para que las subclases
los usen (Microsoft, 2026s, sección Rule description, párr. 4).
    Código generado: Los archivos que produce una herramienta, como Strings.Designer.cs
a partir de un archivo .resx, quedan exentos de esta sección porque se regeneran en cada cambio
y cualquier corrección manual se pierde.
    Código correcto (archivo TurnManager.cs):
namespace BoardGame.Logic;

public sealed class TurnManager
{
}

     Código incorrecto (archivo GameLogic.cs):


                                               59
namespace BoardGame.Logic;

public sealed class TurnManager
{
    public sealed class TurnSnapshot
    {
    }
}

public sealed class ScoreBoard
{
}


6.2.   Regla: orden de los elementos dentro de la clase
   Regla: Orden fijo dentro de una clase: constantes, campos estáticos, campos de instancia,
constructores, propiedades estáticas, propiedades de instancia, eventos, métodos y, al final, tipos
anidados privados (McConnell, 2004).
   Código correcto:
public sealed class DiceRoller
{
    private const int MinimumFaceValue = 1;

    private static readonly Random _random = Random.Shared;

    private readonly int _maximumFaceValue;

    public DiceRoller(int maximumFaceValue)
    {
        _maximumFaceValue = maximumFaceValue;
    }

    public static int StandardFaceCount { get; } = 6;

    public int LastRoll { get; private set; }

    public event EventHandler? DiceRolled;

    public int Roll()
    {
        LastRoll = _random.Next(MinimumFaceValue, _maximumFaceValue + 1);
        DiceRolled?.Invoke(this, EventArgs.Empty);
        return LastRoll;
    }
}

    Código incorrecto:
public sealed class DiceRoller
{
    public event EventHandler? DiceRolled;

    public int Roll()
    {
        LastRoll = _random.Next(MinimumFaceValue, _maximumFaceValue + 1);
        DiceRolled?.Invoke(this, EventArgs.Empty);


                                                60
          return LastRoll;
    }

    private readonly int _maximumFaceValue;

    public int LastRoll { get; private set; }

    public DiceRoller(int maximumFaceValue)
    {
        _maximumFaceValue = maximumFaceValue;
    }

    public static int StandardFaceCount { get; } = 6;

    private const int MinimumFaceValue = 1;
    private static readonly Random _random = Random.Shared;
}


6.3.     Regla: orden y continuidad de directivas using
    Regla: Las directivas using se colocan fuera del espacio de nombres en un único bloque sin
líneas en blanco. Primero van los espacios de nombres de System, en orden alfabético; después,
todos los demás en un solo grupo alfabético, sin separar bibliotecas de terceros y espacios
de nombres propios del proyecto (Microsoft, 2022a, 2022b). El orden alfabético no distingue
mayúsculas de minúsculas, por lo que log4net va después de CoreWCF y antes de Microsoft.
    Descripción: Es el orden que produce el comando de ordenar using del editor con la
configuración siguiente, de modo que no requiere revisión manual:

        csharp_using_directive_placement = outside_namespace

        dotnet_sort_system_directives_first = true

        dotnet_separate_import_directive_groups = false

Las tres opciones tienen aquí su valor predeterminado (Microsoft, 2022a, 2022b): la primera coloca
las directivas fuera del espacio de nombres, la segunda ordena alfabéticamente las de System y
las pone antes de las demás, y la tercera, en false, se describe así:

        Do not place a blank line between using directive groups. (Microsoft, 2022a, sección
        dotnet_separate_import_directive_groups, valor false)

    Código correcto:
using System;
using System.Collections.Generic;
using BoardGame.Core;
using log4net;
using Microsoft.Extensions.DependencyInjection;

namespace BoardGame.Services;

    Código incorrecto:
using log4net;

using System.Collections.Generic;
using Microsoft.Extensions.DependencyInjection;
using BoardGame.Core;


                                                61
using System;

namespace BoardGame.Services;

   Directivas sin usar: No queda ninguna directiva using que el archivo no use. La regla
IDE0005 las marca, y solo corre en la compilación cuando el proyecto genera la documentación
XML, que la Sección 7.3.1 ya pide (Microsoft, 2023h). La página de la regla explica por qué se
pueden quitar:
       If unnecessary, these constructs can be removed without changing the semantics of
       the code. (sección Overview, párr. 1)
    Código correcto (directivas sin usar):
using System.Collections.Generic;
using BoardGame.Core;

namespace BoardGame.Logic;

public sealed class TurnManager
{
    private readonly List<Player> _players = [];
}

    Código incorrecto (directivas sin usar):
using System.Collections.Generic;
using System.Text;
using BoardGame.Core;

namespace BoardGame.Logic;

public sealed class TurnManager
{
    private readonly List<Player> _players = [];
}


6.4.    Regla: agrupación mediante espacios de nombres
     Regla: Todo tipo pertenece a un espacio de nombres que coincide con la carpeta en la que está
el archivo, a partir de la carpeta raíz del proyecto, y que refleja la responsabilidad del archivo. Se
usa la declaración de ámbito de archivo y un solo espacio de nombres por archivo; por ejemplo, los
servicios de guardado en la carpeta Services/Saves se agrupan bajo BoardGame.Services.Saves
(Microsoft, 2026d).
     Descripción: La compilación verifica ambas condiciones: IDE0161 exige la declaración de
ámbito de archivo y IDE0130 exige que el espacio de nombres coincida con la carpeta (Microsoft,
s. f.-a, s. f.-b). La configuración equivalente es:

       csharp_style_namespace_declarations = file_scoped
       dotnet_style_namespace_match_folder = true

    Código correcto (archivo Services/Saves/SaveGameService.cs):
namespace BoardGame.Services.Saves;

public sealed class SaveGameService
{
}


                                                 62
     Código incorrecto (archivo Services/Saves/SaveGameService.cs):
namespace BoardGame
{
    public sealed class SaveGameService
    {
    }
}
```
