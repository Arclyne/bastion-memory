---
tipo: referencia
verificado: 2026-12-08 (cobertura medida por proyecto de pruebas y cambios a propósito en una copia aparte; nada escrito en el repositorio)
---
# Diagnóstico de las pruebas de Bastión

Estado: diagnóstico del 2026-12-08. Es la base del [[plan-pruebas-rehecho|plan de pruebas rehecho]] ([[T-94j-rehacer-el-plan-de-pruebas-de|T-94j]]); sus cifras son las de ese día y las vigentes están en el plan. Esta es la copia compartida. La de trabajo está en `bastion2.0/context/revision-pruebas/diagnostico-pruebas.md` y se vuelve a copiar aquí cada vez que cambia.


Revisión del 2026-12-08 sobre el código actual del proyecto Bastión (con la separación de la partida en subcarpetas ya fusionada). No se cambió nada del repositorio: las mediciones se hicieron sobre el repositorio tal como está y, para romper la lógica a propósito, sobre una copia aparte.

## 1. Cómo se revisó

1. Se contaron las pruebas y se ubicó qué clase de producción revisa cada una.
2. Se midió la cobertura con el recolector que ya trae el SDK de pruebas (`dotnet test --collect "Code Coverage"`), por separado para cada proyecto de pruebas. Juntos, unos proyectos cubren código de otros y el número sale inflado: con todo junto, Domain parece estar al 95 %; con sus propias pruebas, está al 90.8 %.
3. Se buscaron pruebas repetidas comparando el texto de cada prueba: idénticas, con la misma preparación y la misma acción, o con la misma forma y solo otros nombres o números.
4. Se buscaron formas de verificar que pasan aunque el código esté mal.
5. Se rompió la lógica a propósito en una copia del proyecto, un cambio a la vez (cambiar `==` por `!=`, `<` por `<=`, `&&` por `||`, quitar un `!`, invertir un `return true`, sumar 1 a una constante o borrar una llamada), y se corrieron las pruebas para ver si alguna lo detecta. Es lo que hace una herramienta de pruebas de mutación como Stryker.NET, pero a mano y con una muestra. Un cambio que ninguna prueba detecta muestra una prueba que no puede fallar o una regla sin prueba.
6. Se compararon con la sección 12 del estándar.

## 2. Cómo están organizadas hoy

| Proyecto de pruebas | Métodos de prueba | Casos al correr | Qué prueba | Objetos falsos |
|---|---|---|---|---|
| `Bastion.Domain.Tests` | 463 | 555 | `Bastion.Domain` | ninguno |
| `Bastion.Server.Application.Tests` | 756 | 781 | `Bastion.Server.Application` | 45 archivos, unas 2,000 líneas |
| `Bastion.Client.Tests` | 946 | 1,036 | `Bastion.Client` y `Bastion.Client.Networking` | 32 archivos, unas 2,000 líneas |

- En total son 2,165 métodos y 2,372 casos. Solo 93 métodos son `[Theory]`; el resto son `[Fact]`.
- Las tres usan xUnit v3. Ninguna toca SQL Server, la red ni la pantalla.
- Ninguna prueba revisa `Bastion.Server.Adapters` (base de datos, correo y seguridad; 3,630 líneas), `Bastion.Server.Host` (servicios CoreWCF y traductores de fallas; 6,692 líneas) ni `Bastion.Contracts`.
- GitHub no corre las pruebas: el único flujo de trabajo del repositorio es el de Qodana. Una prueba que se rompe solo se nota si alguien corre `dotnet test` en su computadora.

## 3. Cobertura

Cada proyecto medido solo con sus propias pruebas:

| Código | Líneas cubiertas | Ramas cubiertas |
|---|---|---|
| `Bastion.Domain` | 90.8 % | 87.3 % |
| `Bastion.Server.Application` | 95.8 % | 92.0 % |
| `Bastion.Client`, sin las pantallas de Gum | 71.8 % | — |
| `Bastion.Client`, completo | 37.5 % | 47.7 % |
| `Bastion.Client.Networking` | 48.9 % | 36.6 % |
| `Bastion.Server.Adapters` | 0 % (sin pruebas) | — |
| `Bastion.Server.Host` | 0 % (sin pruebas) | — |

Lo que falta, por orden de riesgo:

1. **Las consultas a la base de datos.** Varias reglas del juego no viven en Domain sino en las consultas de `Bastion.Server.Adapters`. Por ejemplo, qué partidas se quedaron sin reloj lo decide `MatchRepository.LoadMatchIdsWithRunOutClock`, y qué jugador lleva demasiado tiempo desconectado lo decide `LoadMatchIdsWithAbsentPlayer`. En las pruebas de Application esas respuestas las da el objeto falso: la prueba llena `FakeMatchRepository.MatchIdsWithRunOutClock` con la partida que quiere y el falso la devuelve tal cual. Si la consulta real estuviera mal, todas las pruebas seguirían pasando.
2. **El servidor de red.** Los servicios de `Bastion.Server.Host` traducen contratos a llamadas de Application y convierten cada rechazo en una falla tipada. Un rechazo mal traducido llega al cliente como «error del servidor», y ninguna prueba lo vería.
3. **Los clientes de red del juego.** `NotificationClient`, `MatchClient`, `FriendClient`, `RoomClient`, `TwoFactorClient`, `ProfileClient`, `ChatClient`, `LeaderboardClient`, `RoomInvitationClient` y `AccountSettingsClient` están al 0 %, igual que `ChannelLifecycle`, `ServerConnection` y `ServiceChannel`. Los clientes de registro, reportes, historial y conversaciones sí tienen pruebas, así que el patrón para probarlos ya existe.
4. **Modelos de vista del cliente con poca cobertura:** solicitudes de amistad (25 %), agregar amigo (26 %), pestaña de chat (35 %), chat del lobby (37 %), panel de amigos (44 %), conversación privada (49 %). `Navigator` (343 líneas, decide a qué pantalla se va) está al 0 %, igual que `SearchChoiceStore` y `LanguagePreferenceStore`.
5. **En Domain**, `MatchSearch` y `ModerationLogEntry` no tienen ninguna prueba.

Las pantallas de Gum (113 archivos, unas 10,000 líneas) están al 0 %. Es lo esperado: se prueban abriendo el juego, no con pruebas unitarias.

## 4. Pruebas repetidas

- **No hay pruebas idénticas.** Ninguna clase tiene dos pruebas con la misma preparación, la misma acción y la misma verificación.
- **Sí hay mucha preparación repetida.** 511 pruebas (206 grupos) repiten exactamente la preparación y la acción de otra de su clase y solo cambian la verificación. Viene de la regla 12.3.2 del estándar (una sola aserción por prueba): un mismo escenario se parte en varias pruebas. Por ejemplo, `TestPlayerCardViewModel` abre la tarjeta de la misma forma en 10 pruebas, y `TestAccount` crea el mismo invitado en 8. No están mal, pero son las que dan la sensación de que todo está repetido.
- **Pruebas que solo cambian el dato.** 486 pruebas (190 grupos) tienen la misma forma y solo cambian nombres o números. Pueden ser una sola `[Theory]` con `[InlineData]`, como ya hacen 93 pruebas. Los grupos más grandes están en `TestVerificationCodePolicy` (12), `TestProfilePolicy` (9), `TestSocialNetworkCatalog` (8) y `TestMatchEndViewModel` (7).
- **La misma clase base se prueba dos veces.** El envío de mensajes vive en `ModeratedChatViewModel`, que heredan el chat del lobby y el privado. Las pruebas `SendMessage_Muted_MutesComposer`, `SendMessage_ChannelForbidden_…`, `SendMessage_InvalidSession_…` y las dos de `SendMessage_ServiceFailure_…` están en `TestLobbyChatViewModel` y otra vez en `TestPrivateConversationViewModel`. `SendMessage_ValidDraft_ConfirmsOwnRow` está tres veces, contando el chat de la partida.
- **Dos pruebas que revisan lo mismo con otro nombre:** `Constructor_QualifiedEntry_HasNoDetail` y `Constructor_QualifiedEntry_HasNoDetailLine` en `TestLeaderboardRowViewModel`.
- **Entre Domain y Application la división está bien.** Domain prueba las reglas y Application prueba qué se guarda y a quién se avisa. Se enciman poco, por ejemplo el elo que se predice al abandonar.

## 5. ¿Pueden fallar las pruebas?

### 5.1 Resultado de romper la lógica

Se hicieron 220 cambios al azar, uno por uno, en una copia del código. Un cambio cuenta como detectado si al menos una prueba falla. No se cuentan los 4 que no compilaron ni los que no cambian lo que hace el programa: quitar una línea de bitácora, asignar un valor que ya tenía o la línea `game.Run()` de `Program`.

| Código | Cambios válidos | Detectados | Se escaparon en código cubierto | Se escaparon en código sin pruebas |
|---|---|---|---|---|
| `Bastion.Domain` | 49 | 43 (88 %) | 2 + 4 constantes | 0 |
| `Bastion.Server.Application` | 56 | 51 (91 %) | 4 | 1 |
| `Bastion.Client`, sobre todo textos, plataforma y navegación | 32 | 13 (41 %) | 8 + 3 constantes | 8 |
| `Bastion.Client`, solo modelos de vista | 38 | 20 (53 %) | 6 + 2 constantes | 10 |
| `Bastion.Client.Networking` | 30 | 9 (30 %) | 3 + 2 constantes | 16 |

La muestra es chica, así que cada porcentaje puede variar unos 7 puntos. Aun así, la diferencia entre capas es clara.

**Lo que dice el resultado.** En Domain y Application las pruebas sí fallan cuando la lógica se rompe: no están hechas solo para pasar. En el cliente se escapa la mitad de los cambios, y en la red, dos de cada tres. El problema más grande no es que las pruebas existentes no puedan fallar. Es que hay mucho código sin ninguna prueba (sección 3) y algunos huecos concretos que se repiten:

- **Constantes que ninguna prueba fija.** De 21 constantes cambiadas, 11 pasaron sin que nada fallara. Las pruebas usan la misma constante como valor esperado, o ninguna prueba la usa:
  - `MatchmakingPolicy.InitialEloWindow` (de 100 a 101): la prueba espera `MatchmakingPolicy.InitialEloWindow`, así que cualquier valor le parece bien.
  - `MatchClockPolicy.OpeningDelaySeconds`, `ProfilePhotoPolicy.SidePixels` y `AccountPolicy.MaximumEmailLength`: igual.
- **Límites sin probar.** Cambiar `<=` por `<` o `>` por `>=` en un borde pasó sin que nada fallara en:
  - el largo máximo del nombre en una red social (`SocialNetworkCatalog`);
  - un cambio de elo de cero en el historial (`MatchHistoryRowViewModel`);
  - cero jugadores calificados en el ranking (`LeaderboardContractTranslator`);
  - tres comparaciones de `JpegOrientationReader`.
- **Reglas sin ninguna prueba:**
  - Un jugador expulsado que después entra por invitación debe dejar de contar como expulsado (`WaitingRoom.AdmitInvitee`). Si se borra esa línea, nada falla.
  - Una contraseña equivocada debe quedar en la bitácora de accesos (`LoginService`). Las pruebas revisan la bitácora cuando la cuenta no existe, está pendiente o entra bien, pero no cuando la contraseña está mal.
  - Al desconectarse, si la partida no existe o el jugador no está en ella, no debe pasar nada (`MatchConnectionService`). Ninguna prueba revisa ninguno de los dos casos.
  - El límite de ráfaga del chat cuando el jugador escribe después de una pausa larga (`ChatRateLimiter`).
  - El aviso de que otra sesión tomó la partida (`NotificationCallback`, `MatchTakenOverNotification`).
  - El lugar que se muestra al terminar una partida de dos jugadores (`MatchEndText.FormatPlace`).
- **Modelos de vista con casos sin probar.** Pasaron sin que nada fallara:
  - invertir la condición de `CanSend` en el chat de la partida (si se puede enviar estando silenciado);
  - invertir `HasNotice` en el inicio de sesión y en la verificación del correo;
  - invertir el texto de «no hay solicitudes» en `FriendRequestsViewModel`;
  - buscar al jugador por el orden de turno equivocado en `MatchConnectionViewModel`;
  - quitar el paso del código en `TwoFactorSettingsViewModel`.
- **Un objeto falso que no se comporta como la base de datos.** Si se borra el `_unitOfWork.SaveChanges()` con el que `ProfilePhotoService` regresa a la foto anterior, nada falla. `FakeUnitOfWork` guarda los cambios en cuanto se hacen, aunque nadie llame a `SaveChanges`; la base real los perdería.
- **Una verificación que no puede fallar.** Si se borra `row.MarkPending()` (la fila propia queda «pendiente» hasta que el servidor confirma), nada falla. Las tres pruebas `SendMessage_ValidDraft_ConfirmsOwnRow` comprueban que la fila *no* está pendiente al final, y eso también se cumple si nunca lo estuvo.

### 5.2 Formas de verificar que dejan pasar errores

- **Verificaciones solo negativas.** 426 pruebas solo comprueban que algo *no* pasó (`Assert.False`, `Assert.Empty`, `Assert.Null`, `Assert.DoesNotContain` o igual a cero). Una prueba así pasa también si el método no hace nada. Está bien cuando hay otra prueba que demuestre que, en el caso contrario, sí pasa. Hay 56 métodos probados solo así (63 pruebas). Ejemplo: `SendMessage_ValidDraft_ConfirmsOwnRow` comprueba que la fila no está pendiente, pero pasaría igual si la fila nunca hubiera estado pendiente.
- **Excepciones genéricas.** 73 pruebas esperan una excepción de .NET (`InvalidOperationException` 40 veces, `ArgumentOutOfRangeException` 24, `ArgumentException` 7, `ArgumentNullException` 2). Pasan si se lanza esa excepción por cualquier motivo, no solo por el que dice el nombre de la prueba.
- **El valor esperado sale del mismo código que se prueba.** 22 verificaciones comparan contra una constante de producción (`ChatPolicy.MessageBurstSize`, `ProfilePolicy.FirstIconId`…), y 5 calculan el texto esperado con la misma función que usa el código (`RankedModes.Describe`, `ChatRejectionText.Describe`). Si el número o el texto están mal, la prueba sigue pasando, porque espera lo mismo que el código produce. El valor esperado debe venir del requisito, como ya hace `TestLoginService` con `FailuresThatLock = 3`.
- **El objeto falso contesta lo que la prueba le pide** (sección 3, punto 1).
- **Una prueba espera con `Task.Delay`** (`TestMainMenuViewModel`, línea 256). Puede fallar o pasar según la velocidad de la máquina.

## 6. Contra el estándar (sección 12)

| Regla | Qué pide | Cómo está |
|---|---|---|
| 12.1.1 | La clase de prueba se llama `Test` más la clase que revisa | Se cumple en todas. |
| 12.2.1 | Nombre en tres partes: método, estado y resultado esperado | Se cumple en todas. |
| 12.3.1 | Preparación, acción y verificación en tres bloques separados por una línea en blanco | 1,789 pruebas tienen los tres bloques. 367 tienen dos: la mayoría no necesita preparación o pone la acción dentro de `Assert.Throws`. 9 tienen uno o cuatro bloques. |
| 12.3.2 | Una sola aserción por prueba; si hacen falta más, un comentario que lo explique | 28 pruebas tienen dos aserciones y ningún comentario. Como el equipo no usa comentarios, hay que partirlas o usar una sola aserción sobre el objeto completo. Otras 7 meten varios valores en una tupla para tener una sola aserción. |

## 7. Cambios que hay que hacer

No conviene rehacer todo desde cero. Las pruebas de Domain y Application detectan casi 9 de cada 10 errores: si se tiran, se pierde eso y hay que volver a escribirlas. Lo que sí hay que hacer, en este orden:

### 7.1 Que las pruebas corran solas

1. Un flujo de trabajo de GitHub que corra `dotnet test Bastion.slnx` en cada PR, con el informe de cobertura. Hoy nada impide fusionar un PR que rompe las pruebas.

### 7.2 Probar lo que hoy no tiene pruebas

2. **Las consultas de la base de datos**, en un proyecto nuevo `Bastion.Server.Adapters.Tests`. Se prueban contra un SQL Server de verdad, porque ni la base en memoria de EF Core ni SQLite traducen las consultas igual que SQL Server. Lo primero son las consultas que deciden reglas:
   - partidas sin reloj y jugadores ausentes demasiado tiempo;
   - participaciones sin terminar;
   - ranking y amigos;
   - sanciones vigentes y reportes.

   Hay dos formas de tener la base para estas pruebas:
   - una base de prueba en el contenedor de Docker que el equipo ya usa, creada con los scripts 01 a 18;
   - una base desechable con Testcontainers, que pide instalar un paquete y tener Docker corriendo.
3. **Los traductores del servidor**, en un proyecto nuevo `Bastion.Server.Host.Tests`: que cada excepción de Application llegue como su falla tipada y que cada contrato se traduzca bien. Son pruebas sin red.
4. **Los clientes de red que faltan** (partida, notificaciones, amigos, salas, invitaciones, perfil, chat, ranking, segundo factor, ajustes de cuenta). Se prueban con el mismo esquema que ya usan las pruebas de los clientes de registro y de reportes.
5. **En el cliente:**
   - `Navigator`, sacando sus decisiones a métodos que se puedan probar;
   - los modelos de vista de amigos y de chat;
   - `SearchChoiceStore` y `LanguagePreferenceStore`, probadas con una carpeta temporal.
6. **En Domain:** `MatchSearch` y `ModerationLogEntry`.

### 7.3 Arreglar las pruebas débiles

7. **Valores esperados que vienen del requisito, no del código.** Hay que cambiar las 22 verificaciones que comparan contra una constante de producción y las 5 que calculan el texto con la misma función del código. El número se escribe en una constante de la prueba, con el valor que pide el caso de uso.
8. **Probar los bordes**: el valor exacto del límite y el de junto. Faltan:
   - el correo de 254 caracteres;
   - el nombre de una red social en su largo máximo;
   - el cambio de elo de cero;
   - cero jugadores calificados en el ranking;
   - las comparaciones de `JpegOrientationReader`.
9. **Las reglas y los casos sin prueba** de la sección 5.1:
   - la expulsión que se borra al invitar;
   - la contraseña equivocada en la bitácora;
   - la desconexión de una partida que no existe o que no es del jugador;
   - la ráfaga después de una pausa;
   - el aviso de partida tomada;
   - el lugar en una partida de dos;
   - los casos de los modelos de vista.

   La sección 5.1 da solo una muestra: hay más casos así. Stryker.NET (punto 21) los encontraría todos.
10. **Verificaciones solo negativas.** Cada una necesita una prueba que demuestre que, en el caso contrario, sí pasa. Los 56 métodos que solo se prueban así son la lista de trabajo. En el chat, por ejemplo, hace falta una prueba de que la fila queda pendiente mientras el servidor no contesta.
11. **Excepciones genéricas.** Cuando el dominio lanza `InvalidOperationException` por varias razones, conviene probar la razón con el método que la devuelve (`FindWallRejection`, `CanBeAbandonedBy`…) en lugar de solo el tipo de excepción.
12. **`FakeUnitOfWork` debe guardar solo al llamar `SaveChanges`.** Así, olvidar ese `SaveChanges` hace fallar una prueba.
13. Cambiar la espera con `Task.Delay` de `TestMainMenuViewModel` por el reloj manual (`ManualTimeProvider`) que ya usan las demás.

### 7.4 Quitar repetición sin perder detección

14. **Juntar en `[Theory]`** los 190 grupos de pruebas que solo cambian el dato (486 pruebas). Bajaría a unos 190 métodos con los mismos casos.
15. **Probar una sola vez lo que vive en la clase base del chat** (`ModeratedChatViewModel` y `ChatComposerViewModel`) y dejar en cada chat solo lo propio.
16. **Dejar una de las dos pruebas iguales** de `TestLeaderboardRowViewModel`.
17. **Escenarios partidos en muchas pruebas.** Donde un resultado tiene `Equals` propio, el estándar permite una sola aserción sobre el objeto completo en lugar de una prueba por campo. Si no, se quedan como están: la repetición viene de la regla 12.3.2.

### 7.5 Estándar

18. **Las 28 pruebas con dos aserciones:** se parten en dos o se verifica el objeto completo.
19. **Las 7 que juntan valores en una tupla:** decidir en equipo si se aceptan como una sola aserción.

### 7.6 Seguir midiendo

20. Revisar la cobertura de cada proyecto de pruebas en cada PR (punto 1).
21. Adoptar Stryker.NET, la herramienta de pruebas de mutación para .NET, para repetir con todo el código lo que aquí se hizo con una muestra. Pide instalar una herramienta de `dotnet`. Conviene correrla en Domain y Application antes de cada entrega.
