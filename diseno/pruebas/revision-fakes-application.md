---
tipo: referencia
verificado: 2026-12-08 (probado en una copia aparte del main de GitHub de ese día; no se cambió código en el repositorio)
---
# Revisión de los adaptadores falsos de las pruebas de Application (T-89a)

Estado: revisión de los objetos falsos de Application. Sus decisiones son [[D-255j-los-fakes-de-application-no-copian|D-255j]], [[D-256j-las-pruebas-de-los-servicios-usan|D-256j]], [[D-257j-el-guardado-se-prueba-como-un|D-257j]], [[D-258j-las-clases-publicas-de-ayuda-de|D-258j]] y [[D-259j-los-fakes-que-solo-responden-y|D-259j]]; cada una dice si ya se aplicó en la rama local `review-application-fakes`. Esta es la copia compartida. La de trabajo está en `bastion2.0/context/revision-pruebas/t-89a-revision-fakes-application.md` y se vuelve a copiar aquí cada vez que cambia.


Fecha: 8 de diciembre de 2026. Base: el main actual de GitHub. Tu rama `communication-tests` solo agrega las pruebas de
contratos, así que Application y sus pruebas son iguales en las dos. No cambié código: todo se probó en una copia aparte.

## 1. Qué pide la tarea y qué revisé

T-89a pide tres cosas de `tests/Bastion.Server.Application.Tests`:

1. **Salida.** Cada `Fake…` implementa exactamente la interfaz de su puerto y no tiene lógica de negocio propia.
2. **Entrada.** Cada prueba entra por el puerto de entrada de Application, sin pasar por el Host ni por atajos.
3. **Reglas.** Cada regla tiene su prueba y cada prueba revisa un solo efecto (D-250a).

Para eso hice esto:

- Leí los 39 fakes y comparé cada método que filtra u ordena con la consulta real del adaptador que reemplaza.
- Revisé qué clase crea cada una de las 42 clases de prueba y si esa clase es un puerto que usa el Host.
- Busqué motivos de rechazo, excepciones y guardados que ninguna prueba revisa.
- En una copia del código borré, uno por uno, los `SaveChanges` y cambié dos motivos de rechazo, y corrí las pruebas
  para ver si alguna fallaba (sección 7).

## 2. Con qué criterio revisé

La tarea pide basarse solo en documentación oficial. Estas son las páginas que usé; cada decisión que tomes debería citar
la que le toca.

| Tema | Página y sección | Qué dice, en resumen |
|---|---|---|
| Tipos de doble | [Best practices for writing unit tests](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices), «Unit testing terminology» | *Fake* es el nombre general. Un *stub* es un reemplazo que la prueba controla y contra el que no se hacen aserciones. Un *mock* es el objeto contra el que sí se verifica. |
| Lógica en el código de prueba | Misma página, «Avoid coding logic in unit tests» | Meter condiciones y ciclos en las pruebas aumenta mucho la probabilidad de errores en ellas. Un fake es código de prueba. |
| Entrada | Misma página, «Validate private methods with public methods» | Lo privado se prueba a través del método público que lo usa. |
| Qué es una prueba unitaria | [Testing in .NET](https://learn.microsoft.com/en-us/dotnet/core/testing/), «Unit tests» | Prueba un componente o método por separado y no toca infraestructura. |
| Consultas del repositorio | [Choosing a testing strategy](https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy) (EF Core), «Repository pattern» | Cuando se reemplaza el repositorio, sus consultas LINQ no quedan probadas; para ellas siguen haciendo falta pruebas contra la base real. |
| Base en memoria | Misma página, «In-memory as a database fake» | Desaconsejado: no tiene transacciones y no se comporta como la base real. |
| Guardar | [Basic SaveChanges](https://learn.microsoft.com/en-us/ef/core/saving/basic) (EF Core), «Adding Data» | Lo agregado llega a la base cuando se llama a `SaveChanges`. |
| Transacciones | [Transactions](https://learn.microsoft.com/en-us/ef/core/saving/transactions) (EF Core), «Default transaction behavior» y «Controlling transactions» | Si un cambio falla, no se aplica ninguno; una transacción abierta a mano se deshace si no se confirma. |
| Preparar datos | Best practices, «Use helper methods instead of Setup and Teardown» | Para preparar escenarios, mejor métodos de ayuda que preparación compartida. |

Con eso separé los fakes en cinco tipos (entre paréntesis, cuántos hay de cada uno):

- **A · Responde y anota (28).** Devuelve lo que la prueba le dio y guarda en una lista lo que el código le manda. Es un stub
  con un registro de lo recibido. No tiene reglas propias.
- **B · Copia exacta de la consulta real (7).** Repite el filtro de la consulta de EF Core en LINQ sobre una lista.
- **C · Copia distinta de la consulta real (2).** Repite la consulta, pero le falta una parte.
- **D · Reemplaza código de Application (1),** no un puerto de salida.
- **E · No se comporta como la base al guardar (1).**

## 3. Resultado por fake

| Fake | Lo reemplaza | Tipo | Qué vi |
|---|---|---|---|
| `FakeMatchRepository` | `MatchRepository` | A | 22 métodos: devuelve lo que la prueba arma y anota cada guardado. Es el mejor modelo de los 39. |
| `FakePlayedMatchRepository` | `PlayedMatchRepository` | A | Devuelve la página armada y anota el filtro recibido. |
| `FakeRoomRepository` | `RoomRepository` | A | Anota y numera; `CloseOpenRooms` siempre devuelve 0. |
| `FakeModeStatisticRepository` | `ModeStatisticRepository` | A | La prueba arma la lista de calificados en orden y el fake cuenta posiciones. No copia la regla real (mínimo de partidas, orden por elo y desempates). Si la estadística no está en la lista devuelve -1; la real nunca devuelve negativo. |
| `FakeFriendshipRepository` | `FriendshipRepository` | A | La prueba arma los amigos. Al agregar una amistad la muestra desde los dos lados, que es la forma del dato. No copia el filtro real de cuentas borradas. |
| `FakeGameModeRepository`, `FakeBannedWordRepository`, `FakeModerationLogRepository` | sus repositorios | A | Devuelven o anotan. |
| Los 9 `Fake…Notifier`, `FakeChatBroadcaster` y `FakePlayerPresence` | `NotificationChannelRegistry` (Host) | A | Anotan cada aviso. |
| `FakeFriendCodeGenerator`, `FakeRoomCodeGenerator`, `FakeTurnOrderShuffler` | sus adaptadores | A | Devuelven lo que la prueba fija. |
| `FakeSessionTokenGenerator`, `FakeVerificationCodeGenerator`, `FakeTwoFactorProvider`, `FakePasswordHasher` | sus adaptadores | A | Un valor fijo válido y otro inválido; el `if` solo elige entre esas dos respuestas. |
| `FakeProfilePhotoFolder`, `FakeVerificationEmailSender` | sus adaptadores | A | Guardan o anotan, y fallan si la prueba lo pide. |
| `FakeReportRepository` | `ReportRepository` | B | Copia `HasDuplicate` (qué reporte cuenta como repetido), `ListSubmissionTimes` y `ListPending`. |
| `FakeAccessLogRepository` | `AccessLogRepository` | B | Copia la ventana de entradas de invitado por dirección IP, con el mismo borde estricto `>`. |
| `FakeVerificationCodeRepository` | `VerificationCodeRepository` | B | Copia «pendiente, del mismo propósito y del mismo hash». |
| `FakeSessionRepository` | `SessionRepository` | B | Copia «abierta = sin `EndedAt`». |
| `FakeSanctionRepository` | `SanctionRepository` | B | Copia el filtro por alcance. |
| `FakeSocialLinkRepository` | `SocialLinkRepository` | B | Copia el orden por `Position`. |
| `FakeFriendRequestRepository` | `FriendRequestRepository` | B | Copia la búsqueda en los dos sentidos. |
| `FakeMessageRepository` | `MessageRepository` | C | No filtra el canal `Friends`, y desempata los mensajes del mismo instante distinto que la consulta real. |
| `FakeAccountRepository` | `AccountRepository` | C | `SearchPlayerIdentities` no aplica `FilterActivePlayers` (solo cuentas registradas y activas). El resto son búsquedas simples. |
| `FakeSessionVerifier` | `SessionVerifier`, que es de Application | D | Lo usan 20 clases de prueba; solo `TestSessionVerifier` usa el real. |
| `FakeUnitOfWork` | `UnitOfWork` | E | Los repositorios guardan en cuanto se les llama, y `SaveChanges` solo cuenta. `RunInTransaction` no deshace nada si falla. |

Los 6 archivos `Notified…` son registros que los notificadores falsos usan para anotar; no son fakes.

Todos los fakes implementan solo la interfaz de su puerto. Los miembros públicos de más (como `AddAccount` o
`SavedMatches`) sirven para preparar o revisar la prueba, y eso no va contra la tarea.

## 4. Decisiones que te tocan

### Decisión 1 · Los fakes que copian una consulta (tipos B y C)

Ejemplo real. La consulta de `ReportRepository`:

```csharp
return samePairReports
    .Where(report => report.MatchId == null && report.RoomId == null)
    .Any(report => report.SubmittedAt >= unattachedSince);
```

La copia en `FakeReportRepository`:

```csharp
return samePairReports.Any(
    report => report.MatchId is null && report.RoomId is null && report.SubmittedAt >= unattachedSince);
```

**El problema.** Las pruebas de `PlayerReportService` pasan por la copia, no por la consulta. Si alguien cambia la
consulta real, nada falla. El caso C ya lo muestra: la búsqueda real de jugadores esconde a los invitados y las cuentas
inactivas, la copia no, y ninguna prueba lo nota. La sección «Repository pattern» de EF Core dice que esas consultas se
prueban contra la base real.

**Opciones:**

- **1a · Dejar las copias y corregir las dos que difieren.** Las pruebas siguen guardando datos y leyendo el resultado.
  - A favor: casi no cambia nada.
  - En contra: la regla sigue en dos lugares y la real sigue sin prueba. Va contra «Avoid coding logic in unit tests» y
    contra el texto de D-254a («sin lógica de negocio propia»).
- **1b · Volver stubs solo los métodos que guardan una regla del juego.** Por ejemplo, la prueba diría «hay un reporte
  repetido» con algo como `_reports.HasDuplicateAnswer = true`. Los filtros simples por identificador (`FindById`,
  `ListByAccount`) se quedan, porque solo buscan un dato guardado.
  - A favor: cumple D-254a y la definición de stub. La prueba de Application revisa qué hace la aplicación con la
    respuesta, que es lo que le toca.
  - En contra: hay que reescribir las pruebas que hoy arman reportes, entradas de invitado o códigos para que se cuenten.
- **1c · Pasar la regla a Application.** Por ejemplo, que el repositorio devuelva los reportes del par y Application
  decida cuál cuenta como repetido.
  - A favor: la regla queda donde la pide la arquitectura.
  - En contra: es un cambio de diseño, más cerca de T-91a que de T-89a.

**Claude sugiere (sin aprobar):** 1b para estos métodos: `HasDuplicate`, `ListSubmissionTimes`,
`ListGuestEntryTimesAfter`, `FindPending`, `ListPending` de códigos, `ListOpen`, `SearchPlayerIdentities` y los tres de
`FakeMessageRepository`. Además, una tarea aparte para probar esas consultas contra SQL Server cuando toque probar los
adaptadores de EF Core, que D-254a dejó para después.

Reglas del juego que hoy viven solo en una consulta y que ninguna prueba cubre, porque el fake no las copia:

- el mínimo de partidas para el ranking y su desempate (`ModeStatisticRepository`);
- esconder cuentas borradas en la lista de amigos (`FriendshipRepository`);
- qué partidas se quedaron sin reloj o con un jugador ausente (`MatchRepository`).

### Decisión 2 · `FakeSessionVerifier`

`SessionVerifier` no es un puerto de salida. Vive en Application, usa `IUnitOfWork` e `ISessionTokenGenerator`, y el
Host también lo llama. Así arma hoy su servicio `TestPlayedMatchService`:

```csharp
private readonly FakeSessionVerifier _sessionVerifier = new();
...
_playedMatchService = new PlayedMatchService(_unitOfWork, _sessionVerifier);
```

**Opciones:**

- **2a · Dejarlo.**
  - A favor: «Testing in .NET» define la prueba unitaria como la de un componente por separado, y un stub puede
    reemplazar cualquier dependencia. `SessionVerifier` tiene sus 13 pruebas propias.
  - En contra: D-254a dice que Application sale solo a fakes de los puertos de salida, y este no lo es.
- **2b · Usar el `SessionVerifier` real sobre el `FakeUnitOfWork` y el `FakeSessionTokenGenerator`, que esas pruebas ya
  tienen.** Un método de ayuda arma la cuenta y la sesión abierta, como pide «Use helper methods instead of Setup and
  Teardown».
  - A favor: cumple D-254a al pie de la letra, y cada prueba revisa la sesión de verdad (vencida, invitado).
  - En contra: hay que cambiar la preparación de 20 clases de prueba.

**Claude sugiere (sin aprobar):** 2b, porque es lo que dice D-254a. Antes conviene preguntarle a Angel si contaba a
`ISessionVerifier` como puerto, porque el Host también lo usa como puerto de entrada.

### Decisión 3 · `FakeUnitOfWork` guarda sin `SaveChanges`

```csharp
public void SaveChanges()
{
    if (SaveFailure is not null)
    {
        throw SaveFailure;
    }

    SaveCount++;
}
```

Con EF Core, lo agregado llega a la base al llamar a `SaveChanges` («Adding Data»). Si falla una transacción, no queda
nada («Default transaction behavior»). El `UnitOfWork` real además limpia lo pendiente con `ChangeTracker.Clear()` si no
se confirmó. El fake hace las dos cosas distinto: los datos quedan visibles aunque nadie guarde, y una transacción que
falla deja lo que alcanzó a agregar.

De los 13 servicios que llaman a `SaveChanges`, 9 no tienen ninguna prueba que revise `SaveCount`. En la copia, quitar
cualquiera de sus 27 llamadas a `SaveChanges` no hizo fallar ninguna prueba (sección 7).

**Opciones:**

- **3a · Dejar el fake y revisar el guardado como un efecto propio.** D-250a ya lo pide: «lo que guarda» y «la
  transacción» van en una prueba cada uno. Sería una prueba por servicio que diga, por ejemplo,
  `ChangePassword_RightPassword_SavesTheChange`.
  - A favor: el fake se queda sin lógica.
  - En contra: hay que acordarse de escribir esa prueba en cada servicio.
- **3b · Que el fake guarde de verdad solo al llamar a `SaveChanges` y deshaga si la transacción falla.**
  - A favor: detecta solo un guardado olvidado.
  - En contra: mete lógica en el fake y en sus 15 repositorios. Va contra «Avoid coding logic in unit tests» y contra
    D-254a, y se acerca a lo que EF Core desaconseja en «In-memory as a database fake».

**Claude sugiere (sin aprobar):** 3a.

### Decisión 4 · Las pruebas que no entran por un puerto

37 de las 42 clases de prueba crean el servicio que implementa un puerto de entrada que usa el Host. Application no tiene
`InternalsVisibleTo`, así que ninguna prueba toca código interno. Cinco clases prueban directo una clase pública de
ayuda:

| Clase de prueba | Qué prueba | Pruebas |
|---|---|---|
| `TestPlayerDirectory` | búsqueda por código o apodo y sorteo de código de amigo | 7 |
| `TestRankingPaging` | cuentas de páginas del ranking | 4 |
| `TestChatMuteStatus` | qué sanción de chat gana | 3 |
| `TestPlayerIdentity` | icono y foto de la identidad | 2 |
| `TestRankingFilter` | filtro global o de amigos | 2 |

**Opciones:**

- **4a · Dejarlas.** Son componentes públicos con reglas propias, como las clases de Domain. «Testing in .NET» llama
  prueba unitaria justo a eso, y «Validate private methods with public methods» habla de métodos privados, no de clases
  públicas.
- **4b · Pasar sus casos a las pruebas del servicio que las usa.** Por ejemplo, los de `RankingPaging` a
  `TestRankingService`. Cumple «sin atajos» al pie de la letra, pero cada caso necesita armar más.

**Claude sugiere (sin aprobar):** 4a, anotando la decisión, porque la tarea pide registrar también lo que se deja igual.

Aparte: siete clases que el Host usa como puertos no tienen clase de prueba propia y solo se prueban a través de otras.
Son `RoomRegistry` (433 líneas), `RoomKeeper`, `RoomPlayerVerifier`, `PrivateMatchCreator`, `RoomSettingsValidator`,
`ChatModerator` y `MatchmakingPlayerVerifier`.

### Decisión 5 · Reglas sin prueba

Lo encontré así:

| Regla | Dónde | Qué falta |
|---|---|---|
| El motivo «código equivocado» del segundo factor y los intentos que quedan | `TwoFactorVerifier` | Las pruebas revisan que no se abra sesión, pero ninguna revisa el motivo: cambiarlo no hizo fallar nada. |
| El motivo «enlaces inválidos» del perfil | `ProfileEditService` | Ninguna prueba lo nombra: cambiarlo no hizo fallar nada. |
| Guardar los cambios | 9 servicios (sección 7) | Ninguna prueba revisa `SaveCount`: quitar cualquiera de los 27 guardados no hizo fallar nada. |
| Del diagnóstico: contraseña equivocada en la bitácora, desconexión sin partida, ráfaga del chat tras una pausa, volver a la foto anterior | `LoginService`, `MatchConnectionService`, `ChatRateLimiter`, `ProfilePhotoService` | Se escaparon en el diagnóstico de pruebas. |

**Propuesta:** una prueba por regla y por efecto (D-250a), escrita por ti después de decidir lo anterior.

## 5. Una prueba, un efecto: ya hay trabajo de Angel

En estas pruebas hay 18 con más de una aserción y 101 grupos con el mismo método y estado (274 pruebas). D-250a dice que
Angel ya juntó esos grupos en un parche (`pruebas-criterio.patch`, rama `tests-by-technique`), hecho sobre un main más
viejo y sin aplicar. No lo encontré en esta computadora ni en GitHub.

Si cambias las pruebas de Application antes de que ese parche entre, los dos cambios van a chocar. Conviene pedirle a
Angel que lo suba o lo aplique primero.

## 6. Lo que se queda igual

Los fakes de tipo A no necesitan cambios. La tarea pide anotar también lo que se deja igual, así que esta lista va en una
decisión, citando «Unit testing terminology»: son stubs con registro de lo recibido.

## 7. Cómo lo comprobé

En una copia del main corrí las pruebas de Application con el código sin cambios. Luego, uno por uno, quité cada
`_unitOfWork.SaveChanges();` de los 9 servicios sin prueba de guardado y cambié los dos motivos de rechazo sin prueba.
Después de cada cambio volví a correr las 781 pruebas y restauré el archivo.

| Cambio en la copia | Pruebas que fallaron |
|---|---|
| Ninguno (punto de partida) | 0 de 781 |
| Quitar uno de los 27 `SaveChanges` de `GuestEntryService` (2), `PasswordChangeService` (2), `TwoFactorSettingsService` (3), `TwoFactorVerifier` (4), `FriendRequestService` (2), `PlayerReportService` (3), `ProfileEditService` (1), `AccountRegistrationService` (9) y `LogoutService` (1) | 0 en cada uno de los 27 |
| `TwoFactorVerifier` rechaza el código equivocado como «código ya usado» | 0 |
| `ProfileEditService` rechaza los enlaces inválidos como «demasiados enlaces» | 0 |

Ningún cambio hizo fallar una prueba. Con la base real, quitar un `SaveChanges` pierde el cambio: el registro no crea la
cuenta, la contraseña no cambia, el reporte no se guarda. Y el cliente mostraría el mensaje equivocado con los dos motivos
cambiados.

## 8. Lo que no revisé

- Las 756 pruebas una por una. Usé búsquedas, la comparación con las consultas y las mutaciones de la sección 7.
- Si las consultas reales son correctas contra SQL Server: eso pide pruebas contra la base, que D-254a dejó para después.
- El parche de Angel, porque no lo tengo.

## 9. Siguiente paso

Elige una opción en las decisiones 1 a 4. Con tus respuestas se anota cada decisión con `nuevo.py decision`, con su cita,
y después escribes los cambios en el orden que elijas. Si eliges 2b, primero hay que preguntarle a Angel.
