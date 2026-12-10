---
tipo: referencia
verificado: 2026-12-09 (cobertura medida por proyecto y prueba por prueba en una muestra de 8 clases, sobre la rama host-isolated-tests; las cifras de los lotes son estimaciones; nada escrito en el repositorio)
---
# Plan de pruebas rehecho

Estado: plan sin aprobar ([[T-94j-rehacer-el-plan-de-pruebas-de|T-94j]]). José aprobó su criterio ([[D-275j-cada-lote-de-pruebas-decide-que|D-275j]]) y decidió que las vistas de Gum no llevan pruebas unitarias ([[D-277j-las-vistas-de-gum-no-llevan|D-277j]]). Lo complementa la [[propuesta-abstracciones]] ([[T-95j-juntar-el-manejo-de-fallas-repetido|T-95j]]). Esta es la copia compartida. La de trabajo está en `bastion2.0/context/revision-pruebas/plan-pruebas-rehecho.md` y se vuelve a copiar aquí cada vez que cambia.


Fecha: 9 de diciembre de 2026. Base: la rama `host-isolated-tests`, la que ya está en GitHub con los lotes 1 a 8.
Las mediciones se hicieron sobre esa rama, sin cambiar nada del repositorio.

Este plan retoma el [[diagnostico-pruebas|diagnóstico de pruebas del 8 de diciembre]] (sus 21 cambios) y lo hace con la misma forma de
trabajo de los lotes 1 a 8. Esos lotes cubrieron el servidor de red y los clientes de red; aquí sigue el resto:
dominio, aplicación y modelos de vista del cliente. Desde el 9 de diciembre, cada lote decide qué prueba sobra y cuál
falta con una combinación de técnicas medida sobre una muestra del proyecto (sección 3).

## 1. Lo que se mantiene

- **Los lotes 1 a 8 se mantienen.** Lo que hicieron (Host aislado, clientes de red contra servicios falsos,
  contratos) no cambia. Solo el lote 15 les aplicaría el criterio de la sección 3, y ese lote espera tu permiso.
- **La forma de probar es la misma:**
  1. Cada capa se prueba aislada, con un objeto falso escrito a mano para lo que usa de la capa de al lado.
  2. Una regla con varios casos se prueba con `[Theory]`: un caso por partición y los dos lados de cada límite.
  3. Una traducción de enumeración lleva una fila por cada valor y un valor desconocido que debe lanzar.
  4. Cada escenario tiene una prueba por tipo de efecto: lo que devuelve, lo que guarda, lo que registra y lo que
     avisa. Los datos de un mismo efecto van en una sola aserción, con el objeto completo o con una tupla.
  5. Cada lote se comprueba rompiendo el código a propósito en una copia, antes y después del cambio.
- **Las vistas de Gum no llevan pruebas unitarias.** Necesitan la tarjeta gráfica y se prueban abriendo el juego, como
  decidiste el 9 de diciembre. Los modelos de vista sí llevan pruebas (lotes 13 y 14).
- **La revisión de los objetos falsos de Application** (la rama local `review-application-fakes`, con 30 pruebas
  más en Application) entra primero, porque los lotes de Application trabajan sobre esos objetos falsos.

## 2. Dónde estamos

| Proyecto | Métodos de prueba | Casos | Líneas cubiertas | Ramas cubiertas |
|---|---|---|---|---|
| Dominio | 463 | 555 | 90.8 % | 87.3 % |
| Aplicación | 756 | 781 | 95.8 % | 92.0 % |
| Cliente: modelos de vista | 814 | 864 | 74.2 % (solo modelos de vista) | — |
| Cliente: red y traductores (lotes 2 y 7) | 707 | 869 | 93.3 % | 96.5 % |
| Host (lotes 3 a 8) | 773 | 901 | 93.0 % | 88.4 % |
| Contratos (lote 1) | 4 | 4 | — | — |
| Base de datos (`Bastion.Server.Adapters`) | 0 | 0 | 0 % | 0 % |

En total son 3,974 casos. El cliente completo, con las vistas de Gum, sigue en 37.5 %. Las vistas, el tema
y las escenas 3D necesitan la tarjeta gráfica y se prueban abriendo el juego.

### Lo que se repite

| Qué | Dominio | Aplicación | Modelos de vista |
|---|---|---|---|
| Pruebas con la misma preparación y acción que otra de su clase; solo cambia la verificación | 121 en 47 grupos | 161 en 66 grupos | 214 en 86 grupos |
| Pruebas con la misma forma que otra de su clase; solo cambian los datos | 156 en 57 grupos | 82 en 38 grupos | 176 en 73 grupos |

La segunda fila sale de comparar la forma del texto. Es una lista de candidatas: cada grupo se revisa a mano antes de
juntarlo.

Además:

- **Traductores del cliente probados directo.** Quedan 99 pruebas en 10 clases (`TestLeaderboardContractTranslator`,
  `TestMatchSnapshotTranslator`, `TestRegistrationContractTranslator` y otras siete). Desde el lote 7, cada cliente
  de red pasa por su traductor real, así que muchas de esas pruebas revisan lo mismo dos veces.
- **La clase base del chat se prueba en cada chat.** Siete pruebas de envío (`SendMessage_Muted_MutesComposer`,
  `SendMessage_ValidDraft_ConfirmsOwnRow` y otras) están en el chat del lobby, en el privado y algunas también en el
  de la partida. Sobran 8.
- **Reglas del dominio probadas otra vez en Application.** Por ejemplo, el elo que se predice al abandonar está en
  `TestMatch` y en `TestMatchAbandonmentService`, y el reloj que todavía tiene tiempo está en `TestMatch` y en
  `TestMatchCloser`. Nueve métodos se prueban con el mismo nombre en las dos capas.
- **Dos pares de pruebas idénticas** en el cliente: cerrar el diálogo en `TestTwoFactorSettingsViewModel` y en
  `TestLeaderboardViewModel`, y la fila confirmada en dos chats.
- **En el Host y en los clientes de red también hay repeticiones.** En una misma operación del Host se prueba varias
  veces el mismo bloque `catch`: que falle el repositorio de salas, el de partidas o la base de datos termina en la
  misma falla. El cliente de invitaciones repite los 16 rechazos de sala que ya prueba el cliente de salas. Y quedaron
  88 pruebas partidas que revisan el mismo efecto, como las tres de guardar el perfil (sesión, icono y enlaces).

### Lo que no tiene prueba

- **Dominio:** `MatchSearch` no tiene ninguna prueba (54 líneas). `Report` está al 68 %.
- **Modelos de vista con menos cobertura:**

  | Clase | Cubierto |
  |---|---|
  | solicitudes de amistad | 60 de 243 líneas |
  | agregar amigo | 37 de 142 |
  | panel de amigos | 119 de 268 |
  | pestaña de chat | 70 de 202 |
  | chat del lobby | 47 de 127 |
  | conversación privada | 116 de 237 |
  | filas de jugador encontrado, de solicitud y de conversación | sin prueba |
  | `SearchChoiceStore` y `LanguagePreferenceStore` (guardan preferencias en un archivo) | sin prueba |
  | `JoinedMatchViewModelSet` | sin prueba |
  | `Navigator` (340 líneas, decide a qué pantalla se va) | sin prueba |

- **Base de datos:** las consultas que deciden reglas del juego (partidas sin reloj, jugadores ausentes, ranking,
  sanciones vigentes) no tienen prueba.

### Pruebas débiles

| Problema | Cuántas | Dónde |
|---|---|---|
| Esperan una constante de producción en vez del valor del requisito | 22 | dominio 9, aplicación 7, cliente 6 |
| Calculan el valor esperado con el mismo código que prueban | 3 | dominio |
| Solo revisan que algo *no* pasó, sin una prueba del caso contrario | 61 métodos (68 pruebas) | sobre todo modelos de vista |
| Esperan `InvalidOperationException` sin revisar la razón | 41 | dominio y aplicación |
| Esperan con `Task.Delay` | 1 | `TestMainMenuViewModel` |

## 3. Cómo se decide qué prueba sobra y cuál falta

Cada lote usa la misma combinación de técnicas, aprobada el 9 de diciembre. Tiene dos partes: cómo se diseñan las
pruebas de un método y cómo se reduce lo que ya existe.

### Al diseñar las pruebas de un método

1. **Un caso base por tipo de efecto:** el camino normal, con datos válidos. Ese mismo caso es el valor válido de
   cada partición y la fila «todo pasa» de cada condición, así que no se repite para cada regla.
2. **Un caso por cada entrada inválida**, nunca dos inválidas en la misma prueba, porque un rechazo puede tapar al
   otro (Myers, partición de equivalencia).
3. **Condiciones compuestas con MC/DC:** con N condiciones bastan N + 1 casos: el caso base y uno por condición, en
   el que solo esa falla. Por ejemplo, la guarda de `ReportDialogViewModel.Send` tiene cuatro condiciones y hoy solo
   se prueba una.
4. **Valores límite solo donde el código compara** (`<`, `<=`, `>`, `>=`), con los dos lados de cada límite.
5. **Lo que solo cambia el dato va en una `[Theory]`**, una fila por partición.

### Al reducir lo que ya existe

1. **Se mide qué recorre cada prueba.** Cada método de prueba se corre solo, con cobertura, y se guarda qué líneas y
   ramas recorre. El script vive fuera del repositorio.
2. **Se elige el conjunto más chico que conserve todo lo siguiente:**
   - cada línea y cada rama que hoy recorre la suite;
   - una prueba por cada método y cada resultado esperado, el que dice el nombre (`ReturnsFalse`,
     `ThrowsNotYourTurnException`);
   - las pruebas que la cobertura no distingue: argumentos nulos (la rama que lanza vive dentro de .NET), límites y
     particiones que pasan por la misma línea, como un apodo válido y uno inválido.

   Una prueba que no aporta nada a esa lista revisa algo que otra ya revisa, y se quita.
3. **Lo que queda del mismo escenario y el mismo efecto se junta** en una sola aserción, con una tupla.
4. **Se confirma con cambios a propósito.** Se corren antes y después en una copia. Si un cambio que se detectaba deja
   de detectarse, la prueba que lo detectaba vuelve.

### Por qué no basta la cobertura

En una muestra de 8 clases de todas las capas (327 casos), cuidando solo la cobertura bastarían 124 casos. Pero entre
los que se irían estaban la prueba de que un apodo válido devuelve `true`, la del límite «la entrada más vieja fue hace
exactamente una ventana» y las de argumentos nulos. Sin ellas, cambios como «siempre devolver `false`» o cambiar `<`
por `<=` ya no fallarían. Por eso la combinación conserva cada resultado esperado y esas pruebas protegidas.

| Clase de la muestra | Casos hoy | Solo juntar en tuplas | Con la combinación |
|---|---|---|---|
| `TestWaitingRoom` (dominio) | 24 | 22 | 19 |
| `TestAccountPolicy` (dominio) | 42 | 42 | 42 |
| `TestGuestEntryService` (aplicación) | 27 | 20 | 19 |
| `TestMatchMoveService` (aplicación) | 39 | 32 | 29 |
| `TestRoomService` (Host) | 83 | 82 | 70 |
| `TestRoomInvitationClient` (red) | 51 | 51 | 34 |
| `TestReportDialogViewModel` | 28 | 27 | 25 |
| `TestPlayerCardViewModel` | 33 | 25 | 25 |
| **Total** | **327** | **301 (−8 %)** | **263 (−20 %)** |

En la muestra, la cobertura de líneas y ramas quedó igual en las tres columnas. La muestra se eligió entre clases con
muchas pruebas, así que puede exagerar el ahorro; por eso las cifras de la sección 4 son rangos.

### Lo que no se usa

- **Juntar varios valores válidos en una misma prueba** (cobertura de cada opción, de Ammann y Offutt). Reduce más, pero
  si la prueba falla no se sabe cuál de los valores la rompió.
- **MC/DC con enmascaramiento.** Solo ahorra cuando las condiciones dependen entre sí, y las guardas de Bastión son
  cadenas de condiciones independientes.

### Fuentes

- Harrold, Gupta y Soffa (1993), *A methodology for controlling the size of a test suite*, ACM TOSEM 2(3), 270–285:
  el algoritmo para elegir el conjunto más chico con la misma cobertura.
  <https://www.doi.org/10.1145/152388.152391>
- Rothermel, Harrold, Ostrin y Hong (1998), ICSM, 34–43: reducir solo por cobertura puede bajar mucho los errores que
  se detectan. <https://bibtex.github.io/ICSM-1998-RothermelHOH.html>
- Jeffrey y Gupta (2007), IEEE TSE 33(2), 108–123: conservar pruebas que otro criterio necesita mejora la detección
  sin perder mucho de la reducción. <https://researchr.org/publication/JeffreyG07/bibtex>
- Shi, Gyori, Gligoric, Zaytsev y Marinov (2014), FSE, 246–256: reducir cuidando los mutantes pierde menos errores
  que reducir solo por cobertura. <https://mir.cs.illinois.edu/gyori/pubs/fse14reduction.pdf>
- Myers, *The Art of Software Testing*, capítulo 4: un caso por cada clase inválida.
  <https://www.cs.purdue.edu/homes/bxd/307/MyersChap04.html>
- Ammann y Offutt, *Introduction to Software Testing*, criterios de partición de entradas (caso base y cada opción).
  <https://cs.gmu.edu/~johnsonb/fall23/lectures/Lecture_17_ISP(6.2).pdf>

### Pruebas que repiten otra capa

La decisión de Angel sobre una técnica por capa (4 de diciembre) descartó quitar pruebas que se repiten entre capas,
porque el Host y la red del cliente no tenían pruebas y esa repetición era la única red. Ahora cada capa tiene sus
pruebas aisladas, así que ese motivo ya no aplica. Aun así, es una decisión de Angel: hay que preguntarle antes del
lote 12.

### Juntar el código que se repite (propuesta aparte, necesita tu aprobación)

El manejo de fallas se repite en tres capas: los 16 clientes de red, los 16 servicios del Host y 50 bloques de 34
modelos de vista. Mientras esté repetido, cubrirlo pide una prueba por cláusula `catch` y por clase. Si cada escalera
se junta en una sola pieza (el canal del cliente, un manejador de errores de CoreWCF con una frontera de sesión, y un
ejecutor de pedidos para los modelos de vista), se prueba una vez ahí y cada clase solo prueba lo que decide ella.

Eso quitaría unos 230 casos más que el plan (entre 180 y 260): de unos 3,620 a unos 3,390, y de unos 2,800 a unos
2,580 métodos. Cambia código de producción, así que va aparte, con su prueba en el juego. El detalle, el código y
las fuentes están en [[propuesta-abstracciones]].

## 4. Lotes

| Lote | Qué | Proyecto | Casos (estimado) | Cobertura (estimado) |
|---|---|---|---|---|
| 9 | Juntar la revisión de los objetos falsos de Application y decidir qué pasa con el parche de Angel | los tres | 30 más en aplicación (ya escritas) | sin cambio |
| 10 | Dominio | `Bastion.Domain.Tests` | 555 → unos 545 (unos 70 menos y 60 nuevos); métodos 463 → unos 365 | líneas 90.8 % → unos 93 %; ramas 87.3 % → unos 96 % |
| 11 | Aplicación | `Bastion.Server.Application.Tests` | 811 → unos 720 (unos 120 menos y 30 nuevos); métodos 786 → unos 670 | líneas unos 96 %; ramas 92.0 % → unos 97 % |
| 12 | Cliente: traductores, chat y pruebas idénticas | `Bastion.Client.Tests` | unos 70 menos | se mantiene |
| 13 | Cliente: modelos de vista sin cubrir | `Bastion.Client.Tests` | unos 130 nuevos | modelos de vista 74.2 % → unos 83 % |
| 14 | Cliente: modelos de vista, una prueba por efecto y pruebas débiles | `Bastion.Client.Tests` | unos 105 menos y 30 nuevos | se mantiene o sube |
| 15 | Host y clientes de red con el mismo criterio (necesita tu decisión) | `Bastion.Server.Host.Tests` y `Bastion.Client.Tests` | Host 901 → unos 745; red unos 110 menos | Host ramas 88.4 % → unos 96 %; red unos 99 % |
| 16 | Consultas de la base de datos contra SQL Server | `Bastion.Server.Adapters.Tests` (nuevo) | unos 40 | Adapters 0 % → consultas de reglas cubiertas |
| 17 | Que GitHub corra las pruebas en cada PR | `.github/workflows` | — | — |

Las cifras son estimaciones: salen de las mediciones de la sección 2 y de la muestra de la sección 3. Cada lote da
las suyas, medidas, al terminar.

Con los lotes 9 a 15 se juntan o se quitan unas 650 pruebas que revisan algo que otra ya revisa, y se agregan unas
270 donde hoy hay ramas o clases sin prueba:

| | Hoy | Con el plan (estimado) |
|---|---|---|
| Casos | 3,974 | unos 3,620 (entre 3,500 y 3,770) |
| Métodos de prueba | 3,517 | unos 2,800 |
| Cobertura | la de la sección 2 | no baja en ningún proyecto; sube en ramas y en modelos de vista |

Sin el lote 13 (las pruebas nuevas de los modelos de vista) serían unos 3,490 casos, con la cobertura de los modelos
de vista en 74.2 %. Sin el lote 15 serían unos 260 casos más.

### Lote 9: juntar lo pendiente

- Juntar la rama `review-application-fakes` en una rama nueva que salga de `host-isolated-tests`.
- **El parche de Angel** hace parte de lo mismo: juntó 106 grupos y agregó 21 casos de bordes del tablero. No está
  en esta computadora y se hizo sobre un main anterior a los PR 84 a 87. Hay dos caminos:
  - **esperar el parche** y aplicarlo antes del lote 10;
  - **rehacerlo con sus mismas reglas** dentro de los lotes 10, 11 y 14, y avisarle a Angel para que no lo aplique
    encima.

  Recomiendo rehacerlo: el parche ya choca con el código actual y las reglas están escritas en su decisión.

### Lote 10: dominio

- **Cubrir lo que falta:** `MatchSearch` (la ventana de elo y cuándo se amplía), lo que falta de `Report` y los bordes
  del tablero que pide la decisión de Angel (fila y columna 0 y última, muro horizontal y vertical, 2 y 4 jugadores).
- **Juntar en `[Theory]` lo que solo cambia el dato**, por ejemplo:
  - `TestRoomPolicy.IsValidCode`: 9 pruebas pasan a una teoría con un caso por partición;
  - `TestSocialNetworkCatalog.ReadProfileLink`: 14 pruebas pasan a dos teorías (enlace válido e inválido);
  - `TestProfilePolicy.FindLinkDefect`: 6 pruebas pasan a una teoría;
  - `TestEloPolicy.CalculateFinalElo`: 6 pruebas pasan a una teoría.
- **Una prueba por efecto**, por ejemplo:
  - `Account.CreateGuest`: 8 pruebas pasan a dos (la cuenta creada y su estado inicial);
  - `Match.StartRanked`: 6 pasan a dos (tablero y reloj);
  - `MovePawn` cuando alguien llega a la meta: 9 pasan a tres.
- **Quitar lo que ya revisa otra prueba**, con el criterio de la sección 3. Por ejemplo, en `TestWaitingRoom` dos
  pruebas de `IsReadyToStart` llegan a `false` por el mismo camino.
- **Completar las ramas a medias:** hay 64 líneas del dominio donde solo se prueba un lado de la condición.
- **Arreglar las débiles:**
  - las 9 constantes y los 3 cálculos pasan a valores del requisito, escritos en la prueba;
  - las pruebas de `InvalidOperationException` revisan la razón con el método que la devuelve (`FindWallRejection`,
    `CanBeAbandonedBy`).

### Lote 11: aplicación

- **Quitar lo que repite reglas del dominio.** Application se queda con lo suyo: qué guarda, a quién avisa, qué
  registra en la bitácora y qué rechazo devuelve. Primero se revisan los nueve métodos que se prueban con el mismo
  nombre en las dos capas.
- **Una prueba por efecto**, por ejemplo:
  - entrar como invitado: 10 pruebas pasan a cuatro;
  - registro: 6 pasan a tres;
  - mover el peón: 5 pasan a dos;
  - iniciar sesión: 4 pasan a dos;
  - abandonar: 4 pasan a dos.
- **Juntar en `[Theory]`** los rechazos que solo cambian el dato, por ejemplo los cuatro de cambiar la contraseña y
  los tres de enviar una solicitud de amistad.
- **Quitar lo que ya revisa otra prueba**, con el criterio de la sección 3. Por ejemplo, al mover el peón hay dos
  formas de llegar a «no es tu turno» por el mismo camino.
- **Completar las ramas a medias:** 55 líneas de aplicación.
- **Las 7 constantes de producción** pasan a valores del requisito.

### Lote 12: cliente, traductores y chat

- **Las 99 pruebas de traductores.** De cada una se revisa si alguna prueba de su cliente de red ya detecta los mismos
  cambios. Se quedan solo las que revisan algo que ningún cliente ejercita, como los bordes de página del ranking o el
  orden del tablero en `MatchSnapshotTranslator`. Estimo que se quitan unas 60. Las pruebas de los clientes de red
  de los lotes 2 y 7 no se tocan: son las que se quedan.
- **El envío de mensajes se prueba una sola vez**, en la clase base del chat. Cada chat se queda solo con lo suyo:
  sobran 8 pruebas.
- **Se quitan los dos pares de pruebas idénticas.**

### Lote 13: cliente, modelos de vista sin cubrir

- **Amigos:** solicitudes, agregar amigo, el panel y las filas de jugador encontrado y de solicitud.
- **Chat:** la pestaña de chat, el chat del lobby, la conversación privada y la fila de conversación.
- **Preferencias:** `SearchChoiceStore` y `LanguagePreferenceStore`, probadas con una carpeta temporal.
- **Partida:** `JoinedMatchViewModelSet`.
- **`Navigator` queda aparte.** Para probarlo hay que sacar sus decisiones a métodos que se puedan llamar sin abrir
  pantallas, y eso cambia código de producción. Va en su propio paso, con prueba en el juego.

### Lote 14: cliente, una prueba por efecto y pruebas débiles

- **Una prueba por efecto en los modelos de vista**, por ejemplo:
  - la tarjeta del jugador: 15 pruebas pasan a cinco;
  - el fin de partida: 6 pasan a tres;
  - la fila del ranking: 8 pasan a dos;
  - reconectar: 4 pasan a dos.
- **Juntar en `[Theory]` lo que solo cambia el dato**, por ejemplo los cuatro estados de error al buscar partida, y
  los títulos y motivos del fin de partida (diez pruebas que pasan a dos teorías).
- **Quitar lo que ya revisa otra prueba**, con el criterio de la sección 3.
- **Completar las condiciones con MC/DC.** Por ejemplo, la guarda de `ReportDialogViewModel.Send` necesita una teoría
  con el diálogo cerrado, enviando y con la respuesta en pantalla; hoy solo se prueba el formulario inválido.
- **Las 61 que solo revisan que algo no pasó** reciben la prueba del caso contrario, cuando no la tienen. Por ejemplo,
  que la fila propia del chat quede pendiente mientras el servidor no contesta.
- **La espera con `Task.Delay`** de `TestMainMenuViewModel` pasa al reloj manual.
- **Las 6 constantes de producción** pasan a valores del requisito.

### Lote 15: Host y clientes de red con el mismo criterio (necesita tu decisión)

Toca las pruebas de los lotes 1 a 8, que pediste mantener. En la muestra es donde más ahorra: `TestRoomService`
pasa de 83 a 70 casos y `TestRoomInvitationClient` de 51 a 34, sin perder cobertura.

- **El mismo `catch` se prueba una vez por operación.** Que falle el repositorio de salas, el de partidas o la base de
  datos termina en la misma falla; basta una de esas pruebas. La sesión inválida ya la revisa la teoría de rechazos.
- **Cada traductor recorre sus valores una sola vez.** Los 16 rechazos de sala quedan en el cliente de salas, y el de
  invitaciones conserva una fila que demuestra que usa el traductor.
- **Las 88 pruebas partidas que revisan el mismo efecto** se juntan en tuplas, como las tres de guardar el perfil.
- **Lo que solo cambia el dato pasa a `[Theory]`:** unos 220 métodos de prueba menos.
- **Completar las ramas a medias:** 27 líneas del Host y 7 de la red.
- Las pruebas de argumentos nulos se quedan: la cobertura no ve la rama que lanza.

### Lote 16: consultas de la base de datos (necesita tu decisión)

Las consultas que deciden reglas del juego se prueban contra un SQL Server de verdad, porque la base en memoria no
traduce las consultas igual. Es la tarea que ya está abierta para eso. Hay dos formas:

- **una base de prueba en el contenedor de Docker** que ya usan, creada con los scripts de `database/`;
- **una base desechable con Testcontainers.** Pide un paquete nuevo y tener Docker corriendo.

Las dos necesitan tu permiso.

### Lote 17: que GitHub corra las pruebas (necesita tu decisión)

Hoy GitHub solo corre Qodana, así que nada impide fusionar un PR que rompe las pruebas. Este lote agrega un flujo que
corre `dotnet test Bastion.slnx` en cada PR y guarda la cobertura. Es configuración nueva del repositorio y necesita
tu permiso. Podría ir antes que los demás lotes.

## 5. Cómo se comprueba cada lote

1. Antes de quitar nada, se mide qué recorre cada prueba del proyecto, y la lista de lo que se quita sale de esa
   medición (sección 3).
2. La solución compila sin avisos y pasan todas las pruebas.
3. La cobertura de líneas y ramas de cada proyecto, medida solo con sus propias pruebas, no baja.
4. Los cambios a propósito se corren antes y después en una copia. No se pierde ninguno, y los que se escapan se
   explican uno por uno.
5. Son solo pruebas, salvo `Navigator`: no hace falta probar en el juego.
6. Cada lote lleva su decisión con citas, como los lotes 3 a 8, y se hace el commit solo con tu aprobación. Las
   técnicas de la sección 3 se citan de sus fuentes (libros y artículos), porque Microsoft y xUnit no las describen.

## 6. Lo que necesito que decidas

1. **El parche de Angel:** esperarlo, o rehacer sus mismas reglas en los lotes 10, 11 y 14 (recomendado).
2. **Quitar pruebas que repiten otra capa:** hay que preguntarle a Angel, porque su decisión lo descartó cuando el Host
   y la red no tenían pruebas.
3. **Citar fuentes que no son documentación oficial:** la regla de Angel pide citar solo Microsoft Learn, xUnit y
   CoreWCF. Las técnicas de la sección 3 vienen de libros y artículos de pruebas de software; hay que avisarle.
4. **El lote 15:** aplica el criterio a las pruebas de los lotes 1 a 8, que pediste mantener. Recomiendo hacerlo al
   final, cuando los demás lotes ya hayan probado el criterio.
5. **Juntar el código que se repite** ([[propuesta-abstracciones]]): aprobar o no cada una de las tres partes. Si se
   aprueban, la de los modelos de vista va antes de los lotes 13 y 14, y las del Host y la red, antes del lote 15.
6. **Por dónde empezar:** recomiendo el lote 9 y después el 10. Los lotes 16 y 17 esperan tu permiso.
