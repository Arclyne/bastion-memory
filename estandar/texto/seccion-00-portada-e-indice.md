---
tipo: estandar-texto
seccion: 0
verificado: 2027-01-02 (copia literal de pdftotext del PDF v2.8; ver [[estandar-v2.8]])
---
# Portada e índice

> **No se modifica.** Es el texto del estándar v2.8, la versión final ([[estandar-v2.8]]). Si el código no coincide, cambia el código.

```text
    Estándar de Codificación C# para Desarrollo de Videojuegos
                                  Versión 2.8 — Juego de Mesa 3D

             Angel Gabriel Aguilar Hernández               José Eduardo Prior Hernández




Índice
1         Introducción                                                                                  5
    1.1         Problemática . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    5
    1.2         Propósito . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   5
    1.3         Idioma del código . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     5
            1.3.1      Regla: todo el contenido del programa en inglés . . . . . . . . . . . . .        5

2       Reglas de Nombrado                                                                              6
    2.1      Variables . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      6
         2.1.1       Regla: camelCase y nombres descriptivos . . . . . . . . . . . . . . . .            6
         2.1.2       Regla: nombres de colecciones en plural . . . . . . . . . . . . . . . . .          7
         2.1.3       Regla: una declaración por línea . . . . . . . . . . . . . . . . . . . . .         8
         2.1.4       Regla: prefijos interrogativos para variables booleanas . . . . . . . . .          8
         2.1.5       Regla: un dato se nombra con un sustantivo . . . . . . . . . . . . . .             8
         2.1.6       Regla: una variable que guarda un control termina con el nombre de
                     su tipo . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       9
    2.2      Métodos . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      10
         2.2.1       Regla: PascalCase y verbo descriptivo . . . . . . . . . . . . . . . . . .          10
         2.2.2       Regla: máximo de parámetros . . . . . . . . . . . . . . . . . . . . . .            11
         2.2.3       Regla: métodos booleanos como pregunta . . . . . . . . . . . . . . . .             12
         2.2.4       Regla: un método propio no declara parámetros out . . . . . . . . . .              13
    2.3      Constantes . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       14
         2.3.1       Regla: PascalCase para constantes . . . . . . . . . . . . . . . . . . . .          14
         2.3.2       Regla: const frente a static readonly . . . . . . . . . . . . . . . . .            14
    2.4      Clases . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     16
         2.4.1       Regla: PascalCase y sustantivo singular . . . . . . . . . . . . . . . . .          16
         2.4.2       Regla: sin prefijos ni abreviaturas poco claras . . . . . . . . . . . . . .        16
         2.4.3       Regla: una clase tiene un tema, no un solo paso . . . . . . . . . . . . .          17
    2.5      Interfaces . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     17
         2.5.1       Regla: prefijo I . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     17
         2.5.2       Regla: correspondencia entre interfaz e implementación estándar . . .              18
    2.6      Campos Privados . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        18
         2.6.1       Regla: prefijo de guion bajo . . . . . . . . . . . . . . . . . . . . . . . .       18
         2.6.2       Regla: misma convención para campos estáticos . . . . . . . . . . . .              19
         2.6.3       Regla: momento de inicialización de un campo . . . . . . . . . . . . .             19
         2.6.4       Regla: una clase declara su constructor . . . . . . . . . . . . . . . . .          20
    2.7      Variables No Utilizadas . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        21
         2.7.1       Regla: excepción sin nombre en catch . . . . . . . . . . . . . . . . . .           21
         2.7.2       Regla: descarte _ en expresiones lambda . . . . . . . . . . . . . . . . .          21
    2.8      Estructuras de Datos: class frente a record . . . . . . . . . . . . . . . . . .            22

                                                     1
         2.8.1       Regla: mutabilidad como criterio de elección . . . . . . . . . . . . . .        22
    2.9      Identidad de los Objetos . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    24
         2.9.1       Regla: identidad mediante clave de negocio . . . . . . . . . . . . . . .        24
    2.10     Valores Mágicos . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     25
         2.10.1      Regla: enumeradores y constantes en lugar de literales . . . . . . . . .        25
    2.11     Propiedades . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   26
         2.11.1      Regla: PascalCase y acceso mínimo necesario . . . . . . . . . . . . . .         26
         2.11.2      Regla: modificación controlada con private set . . . . . . . . . . . .          27
         2.11.3      Regla: propiedad totalmente mutable en objetos de datos . . . . . . .           27
         2.11.4      Regla: cuerpo de expresión solo en catálogos de diccionario . . . . . .         28
    2.12     Eventos . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   30
         2.12.1      Regla: verbo y tiempo verbal . . . . . . . . . . . . . . . . . . . . . . .      30
         2.12.2      Regla: EventHandler y EventArgs . . . . . . . . . . . . . . . . . . . .         31
    2.13     Parámetros de Tipo Genérico . . . . . . . . . . . . . . . . . . . . . . . . . . .       32
         2.13.1      Regla: prefijo T y nombre descriptivo . . . . . . . . . . . . . . . . . . .     32
    2.14     Sufijos por Responsabilidad . . . . . . . . . . . . . . . . . . . . . . . . . . . .     33
         2.14.1      Regla: sufijos definidos por .NET . . . . . . . . . . . . . . . . . . . . .     33
         2.14.2      Regla: sufijos arquitectónicos del proyecto . . . . . . . . . . . . . . . .     33
         2.14.3      Regla: nombre de la clase base al final de la clase derivada . . . . . .        34
         2.14.4      Regla: sin vocabulario de transporte ni sufijo Async . . . . . . . . . .        34
    2.15     Enumeraciones . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     36
         2.15.1      Regla: singular, o plural con [Flags] . . . . . . . . . . . . . . . . . .       36
         2.15.2      Regla: valor None en las enumeraciones de indicadores . . . . . . . . .         36

3       Estilo de Codificación                                                                       37
    3.1      Indentación . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   37
         3.1.1       Regla: cuatro espacios por nivel . . . . . . . . . . . . . . . . . . . . .      37
    3.2      Espaciado . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   38
         3.2.1       Regla: espacio entre palabra reservada y paréntesis, y línea en blanco
                     entre miembros . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    38
         3.2.2       Regla: paréntesis que agrupan una operación . . . . . . . . . . . . . .         39
    3.3      Posición de las Llaves . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    39
         3.3.1       Regla: estilo Allman . . . . . . . . . . . . . . . . . . . . . . . . . . . .    39
    3.4      Uso de var . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    40
         3.4.1       Regla: solo cuando el tipo es evidente . . . . . . . . . . . . . . . . . .      40
         3.4.2       Regla: expresión de colección para crear una colección . . . . . . . . .        42
    3.5      División de Líneas . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    43
         3.5.1       Regla: cómo continuar una instrucción en varias líneas . . . . . . . . .        43
    3.6      Atributos . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   44
         3.6.1       Regla: un atributo por línea, encima del elemento . . . . . . . . . . .         44
    3.7      Controles de Gum . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      44
         3.7.1       Regla: inicializador de objeto al crear un control de Gum . . . . . . .         44

4       Complejidad                                                                                  45
    4.1      Profundidad de Anidamiento . . . . . . . . . . . . . . . . . . . . . . . . . . .        45
         4.1.1       Regla: máximo tres niveles de anidamiento . . . . . . . . . . . . . . .         45
    4.2      Salida Anticipada (Early Exit) . . . . . . . . . . . . . . . . . . . . . . . . . .      46
         4.2.1       Regla: cláusula de guarda con retorno anticipado . . . . . . . . . . . .        46
    4.3      Estructuras de Control . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    47
         4.3.1       Regla: llaves obligatorias en todo bloque . . . . . . . . . . . . . . . . .     47
         4.3.2       Regla: rama default obligatoria en switch . . . . . . . . . . . . . . .         48
    4.4      Reutilización de Código . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     49


                                                   2
           4.4.1      Regla: principio DRY . . . . . . . . . . . . . . . . . . . . . . . . . . .      49
           4.4.2      Regla: una sola definición para cada dato . . . . . . . . . . . . . . . .       50
    4.5        Operador Ternario . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    50
           4.5.1      Regla: solo para seleccionar un valor simple . . . . . . . . . . . . . . .      50
    4.6        Complejidad Ciclomática . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      51
           4.6.1      Regla: máximo de 10 por método . . . . . . . . . . . . . . . . . . . . .        51
    4.7        Coincidencia de Patrones . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     53
           4.7.1      Regla: patrón de tipo en lugar de as con comprobación de nulo . . . .           53

5       Prácticas de Programación Funcional                                                           54
    5.1      Expresiones Lambda . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       54
         5.1.1      Regla: solo para operaciones concisas de una línea . . . . . . . . . . .          54
         5.1.2      Regla: contextos en los que se prohíbe una expresión lambda . . . . .             55
    5.2      Referencias a Métodos . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      57
         5.2.1      Regla: grupo de método sobre lambda de reenvío . . . . . . . . . . . .            57
    5.3      Consultas LINQ a Objetos . . . . . . . . . . . . . . . . . . . . . . . . . . . .         57
         5.3.1      Regla: un operador por línea y materialización aparte . . . . . . . . .           57
         5.3.2      Regla: consulta para filtrar y convertir, foreach para cambiar estado             58

6         Estructura de Archivos                                                                      59
    6.1        Regla: un tipo de nivel superior por archivo . . . . . . . . . . . . . . . . . . .     59
    6.2        Regla: orden de los elementos dentro de la clase . . . . . . . . . . . . . . . . .     60
    6.3        Regla: orden y continuidad de directivas using . . . . . . . . . . . . . . . . .       61
    6.4        Regla: agrupación mediante espacios de nombres . . . . . . . . . . . . . . . .         62

7       Documentación XML                                                                             63
    7.1      A Nivel de Tipo . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      63
         7.1.1       Regla: etiqueta summary en la interfaz del servicio . . . . . . . . . . .        63
         7.1.2       Regla: inheritdoc en la implementación . . . . . . . . . . . . . . . .           63
    7.2      A Nivel de Miembro . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       63
         7.2.1       Regla: orden de las etiquetas param, returns y exception . . . . . .             63
         7.2.2       Regla: qué excepciones se documentan . . . . . . . . . . . . . . . . . .         64
    7.3      Verificación . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   64
         7.3.1       Regla: el compilador exige la documentación de los servicios . . . . . .         64

8       Comentarios Internos                                                                          64
    8.1      Intención e Idioma . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     64
         8.1.1       Regla: explicar el porqué en inglés . . . . . . . . . . . . . . . . . . . .      64
         8.1.2       Regla: referencias a reglas y requisitos . . . . . . . . . . . . . . . . . .     65
    8.2      Comentarios de Línea y de Bloque . . . . . . . . . . . . . . . . . . . . . . . .         65
         8.2.1       Regla: preferir comentarios de línea breves . . . . . . . . . . . . . . .        65
         8.2.2       Regla: comentarios en scripts SQL . . . . . . . . . . . . . . . . . . . .        65
    8.3      Comentarios Especiales . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       66
         8.3.1       Regla: TODO y FIXME solo en ramas de trabajo . . . . . . . . . . . . .           66

9       Manejo de Errores y Excepciones                                                               66
    9.1      Convenciones . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     66
         9.1.1      Regla: variable de excepción nombrada ex . . . . . . . . . . . . . . . .          66
         9.1.2      Regla: orden de las cláusulas catch . . . . . . . . . . . . . . . . . . .         67
    9.2      Excepciones Encadenadas . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        67
         9.2.1      Regla: preservar la excepción original como causa . . . . . . . . . . .           67
         9.2.2      Regla: throw; en lugar de throw ex; . . . . . . . . . . . . . . . . . .           68


                                                    3
     9.3        Restricciones . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   69
            9.3.1       Regla: prohibido capturar o lanzar Exception genérica . . . . . . . .           69
            9.3.2       Regla: preferir excepciones predefinidas . . . . . . . . . . . . . . . . .      70
     9.4        Comprobación de Nulos . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       71
            9.4.1       Regla: referencias anulables y validación de argumentos . . . . . . . .         71
            9.4.2       Regla: valor alternativo con ?? cuando una expresión puede ser nula .           72
            9.4.3       Regla: un método no devuelve null . . . . . . . . . . . . . . . . . . .         74
            9.4.4       Regla: leer un diccionario que puede no tener la clave . . . . . . . . .        74
     9.5        Liberación de Recursos . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      75
            9.5.1       Regla: la clase dueña de un recurso lo libera . . . . . . . . . . . . . .       75
            9.5.2       Regla: cerrar un canal WCF con Close y Abort . . . . . . . . . . . .            76
     9.6        Diseño de Excepciones Propias . . . . . . . . . . . . . . . . . . . . . . . . . .       77
            9.6.1       Regla: constructores de una excepción propia . . . . . . . . . . . . . .        77
            9.6.2       Regla: un rechazo cruza el contrato como falla tipada . . . . . . . . .         78
     9.7        Código asíncrono . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    79
            9.7.1       Regla: un manejador async void no deja escapar excepciones . . . . .            79
            9.7.2       Regla: contratos e interfaces sin Task . . . . . . . . . . . . . . . . . .      80
            9.7.3       Regla: un bloqueo usa el tipo Lock . . . . . . . . . . . . . . . . . . . .      81

10      Inyección de Dependencias                                                                       82
     10.1     Inyección por Constructor . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       82
          10.1.1      Regla: inyección por constructor y dependencia de abstracciones . . .             82
     10.2     Raíz de Composición . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       83
          10.2.1      Regla: los servicios se construyen solo en la raíz de composición . . . .         83
     10.3     Localizador de Servicios . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      84
          10.3.1      Regla: prohibido pedir servicios al contenedor . . . . . . . . . . . . . .        84
     10.4     Proveedor de Tiempo . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .         85
          10.4.1      Regla: el tiempo se obtiene de un TimeProvider inyectado . . . . . .              85

11      Bitácoras                                                                                       86
     11.1     Niveles de Registro . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     86
          11.1.1      Regla: elección del nivel según la severidad del evento . . . . . . . . .         86
     11.2     Restricciones . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     87
          11.2.1      Regla: prohibido Console.WriteLine como bitácora . . . . . . . . . .              87
     11.3     Formato de Mensajes . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .         88
          11.3.1      Regla: acción, contexto y excepción separada . . . . . . . . . . . . . .          88

12      Pruebas Unitarias                                                                               88
     12.1     Nomenclatura de las Clases de Prueba . . . . . . . . . . . . . . . . . . . . . .          88
          12.1.1     Regla: prefijo Test . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      88
     12.2     Nomenclatura de Métodos de Prueba . . . . . . . . . . . . . . . . . . . . . . .           88
          12.2.1     Regla: patrón método-estado-comportamiento esperado . . . . . . . .                88
     12.3     Estructura Interna (Patrón AAA) . . . . . . . . . . . . . . . . . . . . . . . .           89
          12.3.1     Regla: separar Arrange, Act y Assert con líneas en blanco . . . . . . .            89
          12.3.2     Regla: una única aserción por prueba . . . . . . . . . . . . . . . . . .           89

13         Declaración de Uso de Inteligencia Artificial                                                90

14         Referencias                                                                                  90




                                                     4
```
