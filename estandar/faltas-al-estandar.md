---
tipo: referencia
verificado: 2027-01-02 (rama match-return-tests de Arclyne/bastion, 3fd94050, contra el estándar v2.8; solo se leyó el código, nada se corrigió en el repositorio)
---
# Faltas al estándar en los 98 commits de José

Un agente leyó los 98 commits que José tenía sobre el `main` de GitHub, del primero del inicio de sesión (CU-01) al último de la reconexión (CU-19). En cada uno revisó las 12 secciones del estándar v2.8, y Fable comprobó cada informe antes de seguir.

- **Siguen 269 faltas:** 132 tocan el código ([[T-285j-corregir-las-108-faltas-al-estandar|T-285j]]) y 137 están solo en las pruebas ([[T-286j-corregir-las-125-faltas-al-estandar|T-286j]]). Otras 11 ya se corrigieron en commits posteriores.
- **Casi todas son de forma:** condiciones, nombres y `return`. Ninguna cambia lo que ve quien juega, según la lectura del código.
- **Ninguna está corregida en el repositorio.** El plan está abajo, en once lotes. Al corregir una falta se borra su renglón de esta nota.
- **Los números de sección son de la v2.8,** la versión final, que está en [[reglas]]. El estándar no se modifica: se corrige el código.
- **Los renglones** de los primeros 85 commits son de la versión e3416551, y los de la tabla de los últimos 13, de la 3fd94050.
- **Dudas para el equipo:** [[Q-48j-que-reglas-del-estandar-alcanzan-a|Q-48j]] para las pruebas y [[Q-49j-como-se-leen-las-reglas-del|Q-49j]] para lo demás. Los casos sueltos tienen su tarea ([[T-288j-mirar-los-nueve-casos-sueltos-que|T-288j]]).

## Plan para corregirlas

Son once lotes, en orden: cada uno parte del anterior y lleva un commit. El código ya está escrito y probado en una copia, pero **ninguno está aplicado**; José aprueba cada lote antes de empezar. La columna «Lote» de las tablas dice cuál corrige cada falta.

| Lote | Qué corrige | Cambia | Faltas | Tarea |
|---|---|---|---|---|
| 1 | Fallas sin declarar y datos sin revisar | Juego y servidor | 9 | T-293j |
| 2 | Código repetido del servidor | Servidor | 10 | T-294j |
| 3 | Código repetido del juego | Juego | 6 | T-295j |
| 4 | Guardas al inicio | Juego y servidor | 20 | T-296j |
| 5 | `return`, condiciones y consultas | Juego y servidor | 39 | T-297j |
| 6 | Nombres del servidor | Servidor | 13 | T-298j |
| 7 | Nombres del juego | Juego | 19 | T-299j |
| 8 | Final de la partida y reconexión | Juego y servidor | 20 | T-300j |
| 9 | Nombres y forma de las pruebas | Pruebas | 81 | T-301j |
| 10 | Lambdas de las pruebas | Pruebas | 29 | T-302j |
| 11 | Una comprobación por prueba | Pruebas | 13 | T-303j |

- **Tres faltas** necesitan dos lotes, así que la columna suma más que el total.
- **Las 13 con «—»** son las clases de prueba con el nombre de un tema (24 clases). No tienen lote: esperan la [[Q-48j-que-reglas-del-estandar-alcanzan-a|Q-48j]].
- **Base temporal:** los lotes 2, 5 y 8 cambian consultas o transacciones. Antes de su commit se prueban en LocalDB, con el permiso de José.
- **Probado en la copia:** pasan las 6,986 pruebas que no piden Docker, y el servidor arma todos sus servicios. Falta verlo en el juego y con una base real.
- **Los PR Arclyne/bastion#121 a Arclyne/bastion#133 ya están en main** (2027-01-02), con el mismo código que se revisó. Si main cambia antes de aplicar los lotes, hay que revisar que los parches todavía entren.

## Las que conviene ver primero

1. **El contrato no declara una falla.** `CompleteLogIn` y `CompleteLogInWithEmailCode` pueden mandar `InvalidCredentialsFault`, y `IAccountService.cs:69-72` y `:123-126` no la declaran ni la documentan. Si llegara a pasar, el cliente recibiría un error sin tipo. Hoy no pasa, porque ninguna operación borra cuentas. Commit 02.
2. **Falta documentar `ConcurrentChangeException`** en `ISessionExpiryService.cs:10-15` (commit 15) y en `ResendVerificationCode`, `IAccountRegistrationService.cs:63` (commit 21).
3. **Código repetido en el servidor y el dominio.** `FindSavedMatch` está en dos clases, `PlayFromThisDevice` en dos, los tres renglones que pasan el turno y guardan la salida en otras dos, y hay pares de métodos casi iguales en `UnitOfWork`, `Account` y `WaitingRoom`. Un arreglo en uno se puede olvidar en el otro. Commits 03, 12, 14, 72, 73 y 83.
4. **Código repetido en el cliente.** Los avisos del código por correo están copiados en `LoginCodeViewModel` y `TwoFactorSettingsViewModel`, y la pausa de medio segundo antes de contestar está escrita en varias ventanas. Commits 10, 60 y 68.
5. **Miembros públicos sin `ThrowIfNull`:** `GuestPolicy.cs:52`, `ProfilePhotoPolicy.cs:17 y 23`, `BoardSceneLayout.cs:62` y el constructor de `BoardScene.cs:44`. Commits 26, 45, 79 y 84.
6. **Acciones que devuelven un `bool` que su nombre no explica,** por ejemplo `RecordFailedTwoFactorCode` en `Account.cs:265` o `RegisterChannel` en `INotificationChannelRegistry.cs:11`. Quien las llama tiene que abrir el método para saber qué significa el resultado.
7. **Las clases de prueba por tema** (`TestPrivateRoomKicks`, `TestMatchRefresh` y otras). Son 23 y se resuelven con una sola decisión del equipo; es la primera pregunta de la lista de dudas.

## Las reglas que más fallaron en los primeros 85

| Regla | Faltas | Commits |
|---|---|---|
| 4.2.1 · Guardas al inicio, no todo el cuerpo dentro de un `if` | 26 | 25 |
| 5.1.2 · Una lambda no cambia una variable de fuera | 18 | 18 |
| `return` con una operación, un `?:`, un cast o una llamada dentro de otra (acuerdo del equipo) | 18 | 15 |
| 2.12.2 · El manejador se llama `Handle` y el nombre del evento | 17 | 17 |
| 12.1.1 · La clase de prueba lleva el nombre de la clase que examina | 13 | 13 |
| 2.1.4 · Un `bool` empieza con `is`, `are`, `has`, `can` o `should` | 13 | 13 |
| 4.4 · Código y constantes repetidos (4.4.1 y 4.4.2) | 11 | 11 |
| 2.1.5 · Las variables y los parámetros son sustantivos | 10 | 10 |
| 2.2.3 · Una acción que devuelve `bool` lo dice en su nombre (acuerdo del equipo) | 10 | 11 |
| 12.3.2 · Una aserción por prueba | 9 | 9 |
| 5.1.1 · Lambdas cortas y guardadas en una variable | 9 | 9 |
| 5.3.1 · La consulta se guarda antes de convertirla, con un operador por renglón | 9 | 9 |
| 2.11.1 · Las propiedades son sustantivos o adjetivos | 7 | 7 |
| 2.11.4 · Propiedades calculadas con `=>` (2.11.4 y un acuerdo del equipo) | 7 | 8 |
| 3.2.1 · Renglón en blanco antes y después de un campo de varios renglones | 7 | 7 |
| 3.4.2 · Las colecciones se crean con `[]` | 7 | 7 |
| 2.1.2 · Las colecciones van en plural | 5 | 5 |
| 9.4.1 · `ThrowIfNull` en los miembros públicos | 4 | 4 |
| 9.4.3 · Ningún método declara un retorno anulable | 4 | 4 |
| 2.14.4 · Los métodos propios no llevan `Async` | 3 | 3 |
| 3.5.1 · Cómo partir una instrucción en varios renglones | 3 | 3 |
| 6.2 · Orden de los miembros de una clase | 3 | 3 |
| 7.2.2 · Las excepciones que salen se documentan y se declaran en el contrato | 3 | 3 |
| 9.4.4 · Cómo leer un diccionario | 3 | 3 |
| Acuerdo del equipo · Una condición que mezcla «y» con «o» | 3 | 3 |
| Acuerdo del equipo · Lo que solo usa su clase va en `private` | 3 | 3 |
| 2.1.6 · El campo de un control dice qué control es | 2 | 2 |
| 10.1.1 · La bitácora es un campo estático con el tipo de la clase | 1 | 1 |
| 2.2.2 · Tres parámetros como máximo | 1 | 1 |
| 2.4.1 · Las clases van en singular | 1 | 1 |
| 9.4.2 · El nulo que solo lanza se escribe con `??` (acuerdo del equipo) | 1 | 1 |
| 9.7.1 · En un `async void`, todo va dentro del `try` | 1 | 1 |
| Acuerdo del equipo · Comprobar que un constructor lanza con `Func<T>` | 1 | 1 |

Las cuatro primeras juntan una de cada tres faltas. La 4.2.1 aparece casi siempre igual: un método corto que pregunta algo y mete todo su trabajo dentro del `if`. La 5.1.2 solo falla en las pruebas, cuando una lambda guarda en una variable lo que vio un evento. La 2.12.2 también es casi toda de las pruebas, con métodos `Record…` o `Count…` que atienden un evento. Las que más aparecen en el código son la 4.2.1 y la del `return`.

La 12.1.1 empezó a repetirse en las salas privadas: desde el commit 68, muchos temas nuevos abrieron su propia clase de prueba.

## Dudas que deciden José o el equipo

### Preguntas que cubren muchos casos

1. **¿Se permiten clases de prueba por tema?** La 12.1.1 pide el nombre de la clase examinada. Juntarlas dejaría muy largas a `TestPrivateRoomViewModel`, `TestPrivateRoomService` y `TestMatchPlayViewModel`. Un acuerdo que permita `Test` + clase + tema resuelve las 23, aunque varias tendrían que cambiar de nombre para decir la clase completa.
2. **¿Qué reglas alcanzan a las pruebas?** El estándar no las exime y los acuerdos no lo aclaran. Depende de esto:
   - `default!` y `null!` en comparadores y en pruebas de nulos (36 informes);
   - números y textos sueltos (47 informes);
   - dobles y pruebas `[Theory]` sin `ThrowIfNull` (34 informes);
   - preparación repetida entre pruebas (67 informes);
   - `exception as MiExcepcion` seguido de `?.` (17 informes);
   - una llamada dentro de otra en el `return` (16 informes);
   - comparar una tupla o una lista para revisar dos cosas (12 informes);
   - `TheoryData` con `=>` (6 informes);
   - el nombre de la prueba empieza con un evento o un paso y no con el método (34 informes);
   - pruebas sin bloque de acción, porque la llamada va dentro de la aserción (12.3.1, 13 informes).
3. **¿Cuándo hace falta la guarda de la 4.2.1?** Se contó como falta cuando todo el cuerpo va dentro del `if`. Quedó como duda cuando el método ya hizo algo y solo su último paso está en un `if`. Hay más de 20 así.
4. **¿Qué cabe en un `return`?** Los acuerdos permiten «una condición corta» y no dicen cuántas partes ni si puede llevar llamadas (commits 45, 62, 68, 70, 79 y 83). Tampoco dicen si la regla vale fuera del `return` (commits 64, 67 y 69), ni para una consulta de un solo operador.
5. **¿Un `?:` en una propiedad con `=>` de un view model es falta?** Un acuerdo del equipo dejó los view model para su capa, así que quedó como duda. `ProfilePhotoViewModel.CanRemove` sí está en la lista de faltas, pero por otro motivo: mezcla «y» con «o» en la misma condición (acuerdo del equipo). Las dos cosas conviven. Falta decir también qué pasa con las propiedades del cliente que ninguna vista enlaza, como `IsTooLarge`, `IsBusy` y `PrivateRoomViewModel.HasOpenDialog`.
6. **¿Un `catch` de `Application` puede registrar y después lanzar?** La 11.1.1 dice que no; la 9.2.1 y el acuerdo de que `Host` no registra lo hacen necesario.
7. **¿Cuentan los `catch` y los brazos de un `switch` para la complejidad de 10?** Si cuentan, hay métodos `Translate…Failures` que se pasan.
8. **¿Una clase estática puede recibir el repositorio o la unidad de trabajo como parámetro?** Lo hacen `ClientVersionCheck`, `PasswordLock`, `ActiveSessions` y `MatchBoardSize`; la 10.1.1 pide que llegue por el constructor.
9. **¿El método que eleva un evento tiene que llamarse `On…`,** o eso solo vale cuando ese método existe aparte? En el cliente casi nunca existe.
10. **¿`Handle…Requested` vale** cuando un método atiende el clic y la tecla Enter?.
11. **Nombres.** ¿Se aceptan participios solos como `rejected` (33 informes), palabras que son sustantivo y verbo como `check` o `search` cuando el tipo ya dice qué es, un delegado con verbo que se suscribe a un evento, una clase estática de ayuda en plural como `ActiveSessions`, `Try…` que no devuelve `bool` y `Server` dentro de un nombre?
12. **Forma.** ¿Puede ir en un renglón el inicializador de un objeto? ¿Puede una lambda de una sola llamada partirse en varios renglones? ¿El número de un campo estático con nombre necesita su propia constante? ¿Y el `0` o el `1` sueltos?
13. **Lo que ya venía de antes.** El orden de los métodos privados (39 informes), el `catch` y el registro de accesos repetidos y el orden de miembros en archivos que ya lo tenían cambiado. ¿Se arregla aparte o se deja?
14. **¿Una propiedad con `=>` vale cuando la declara una interfaz propia?** El estándar pone un ejemplo que parece permitirlo. `NotificationClient.IsConnected` se contó como falta en el commit 16, y el mismo caso quedó como duda en el 95.
15. **¿Cómo se registra un rechazo esperado del servidor?** La 11.1.1 pide el nivel `Warn` y la excepción. El juego escribe los rechazos de salas, retos, tablas y reportes en `Info`, sin ella.
16. **¿Se permite `volatile` para un solo `bool`,** o siempre va un `Lock`? (commit 95).
17. **¿`TryAdd` y `TryRemove` pueden ir directo en el `if`?** La 9.4.4 solo habla de `TryGetValue` (commit 95).
18. **¿Se comparte el tamaño del botón** de `LostConnectionOverlay`, que es igual al de `LeaveSessionFooter`? (commit 94).

### Casos sueltos que vale la pena mirar

- **Una falla de la base de datos se pierde.** En `RoomKeeper.SaveSettingsOrRestore` (:260), si tampoco se pueden regresar las opciones anteriores, la excepción original no se registra (commit 74).
- **`_ = RefreshMatch();`** en `MatchConnectionViewModel.cs:582` no espera la tarea; una excepción que `AskForMatch` no conozca no se vería (commit 80).
- **`EndRestrictedVerification`** (`LoginCodeViewModel.cs:473`) da el texto de cuenta bloqueada a cualquier motivo que no sea veto o suspensión, también a los que se agreguen después (commit 02).
- **`_roomsByCode[code]`** en `RoomRegistry.cs:296 y 306` lanza `KeyNotFoundException` si la sala ya no está (commit 73).
- **`foundGameMode.GetValue()`** en `RankedMatchCreator.cs:178` se pide sin preguntar antes si se encontró (commit 64).
- **Cuatro `catch`** de `PngPixelData` y `PngPhotoContent` contestan «no es una foto» sin que la causa llegue a la bitácora (commit 45).
- **Si dos parejas fallan a la vez** al crear su partida, se registra un solo renglón que no dice de qué pareja es cada falla (commit 65).
- **Pruebas que descartan la excepción** con `_ = Record.Exception(…)` sin comprobar que ocurrió (commits 65, 67 y 81).
- **Dos textos que quedaron viejos:** el encabezado «22 of 22» del script 22 (ya hay 26) y el resumen de `RejoinMatch` en `IMatchConnectionService`, que desde el commit 80 ya no es del todo cierto.
- **La bitácora cuenta una salida que no pasó.** `MatchAbandonmentViewModel.EndSession` (:455) escribe que el jugador no pudo salir de la partida. También lo llama `LoadPreview` (:340), cuando el jugador solo abrió la pregunta (commit 87).
- **La base caída llena la bitácora.** `MatchConnectionWatcher.RecoverMatchesAfterRestart` (:72) escribe un error por segundo mientras no puede recuperar las partidas. La misma clase calla las fallas repetidas de una desconexión (commit 95).
- **Una falla con dos significados.** Mientras las partidas no se recuperan, `MatchGate.EnsureOpen` (:75) lanza `MatchRepositoryException`, la misma excepción que cuando falla la base. Quien la atrapa no puede distinguirlas (commit 95).
- **Tres contratos con la documentación corta:** `FindOngoingMatch`, que ya dice también qué partida terminó sin que la vieras; `RejoinMatch`, que guarda que ya viste el final; y `ExpireRunOutClocks`, que perdona las pausas del servidor (commits 91, 95 y 97).
- **Tiempos escritos a mano en las pruebas.** `TestMatchConnectionCatchUp` usa 64 y 65 segundos en lugar de calcularlos con `MatchConnectionPolicy.ReturnDelay` (commit 93).
- **Más pruebas que descartan la excepción** con `_ = Record.Exception(…)` (commits 90, 91 y 95).

## Faltas que siguen, por regla

Cada renglón es una falta. La ruta y el número son de la última versión; cuando hay varios archivos, los que siguen al primero a veces van sin la carpeta porque es la misma. «Commit» es el número de la lista y su clave.

### 4.2.1 · Guardas al inicio, no todo el cuerpo dentro de un `if` (26)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 4 | src/Bastion.Client/Screens/Login/LoginView.cs:114 y :122 | HandleIdentifierKeyDown y HandlePasswordKeyDown tienen todo el cuerpo dentro de un if | 01 | guarda if (e.Key != Keys.Tab) { return; } y la acción después |
| 4 | src/Bastion.Server.Host/Sessions/NotificationChannelRegistry.cs:493 y tests/Bastion.Client.Tests/Fakes/FakeRoomInvitationClient.cs:70 | lo principal del método queda dentro del `if` | 14 | guarda con `return` al inicio |
| 9 | tests/Bastion.Client.Tests/Fakes/FakeLanguageService.cs:46 | lo que hace el método queda dentro del `if` | 17 | guarda con `return` al inicio |
| 4 | src/Bastion.Client/Controls/InputChain.cs:44; src/Bastion.Client/Screens/Registration/EmailVerificationView.cs:52 | lo que hace el método queda dentro del `if` | 20 | guarda con `return` al inicio |
| 4 | src/Bastion.Client/Screens/Login/LoginView.cs:90 | todo el cuerpo de `FocusFirstFieldWhenRejected` dentro del `if` | 26 | guarda con `return` al inicio |
| 4 | src/Bastion.Client/Controls/InputChain.cs:36 | lo que hace `ReleaseFocus` queda dentro del `if` | 29 | guarda con `return` al inicio |
| 9 | tests/Bastion.Server.Application.Tests/Accounts/TestLoginService.cs:1131 y TestPasswordChangeService.cs:703 | el cuerpo de `ReplacePasswordAfterTheCheck` queda dentro del `if` | 30 | guarda con `return` si todavía no toca |
| 9 | tests/Bastion.Server.Application.Tests/Accounts/TestLoginService.cs:1141, 1150, 1159, 1169 y 1178; TestTwoFactorSettingsService.cs:919, 929 y 938 | el cuerpo de ocho métodos `…AfterTheCheck` queda dentro del `if` | 36 | un solo método que cuente, con guarda, y reciba el cambio |
| 4 | src/Bastion.Client/Screens/TwoFactorCountdown.cs:50 | todo el cuerpo de `Refresh` dentro de un `if` | 38 | guarda `if (!_isRunning) { return; }` |
| 4 | src/Bastion.Client/Controls/InputChain.cs:57, src/Bastion.Client/Screens/MainMenu/Settings/ProfileEditViewModel.cs:450 y tests/Bastion.Client.Tests/Fakes/FakeProfileClient.cs:144 | el trabajo del método dentro de un `if` que solo descarta un caso | 42 | guarda con `return` al principio |
| 4 | src/Bastion.Client/Screens/MainMenu/Settings/ProfileEditViewModel.cs:633 | todo lo que sigue a la condición queda dentro de un `if` | 43 | guarda con `return` |
| 4 | src/Bastion.Client/Screens/MainMenu/Profile/PlayerCardViewModel.cs:497 | todo el cuerpo de `ShowActions` dentro de un `if` | 51 | guarda que sale pronto |
| 4 | src/Bastion.Client/Screens/MainMenu/Profile/PlayerCardActionsViewModel.cs:228 | todo `EndFriendship`, después de `ThrowIfNull`, dentro de un `if` | 52 | guarda que sale pronto |
| 4 | src/Bastion.Client/Screens/MainMenu/Profile/PlayerCardViewModel.cs:320 | todo el cuerpo de `HandleProfileSaved` dentro de un `if` | 55 | guarda que sale pronto |
| 9 | tests/Bastion.Server.Host.Tests/Fakes/FakeNotificationCallback.cs:130 | todo el cuerpo de `LoseChannelIfAsked` dentro de un `if` | 57 | guarda que sale pronto |
| 9 | tests/Bastion.Server.Application.Tests/Accounts/TestPasswordChangeService.cs:713 | después de contar, todo `LockAccountAfterTheCheck` queda dentro de un `if` | 57 | guarda que sale pronto |
| 4 | src/Bastion.Client/Screens/MainMenu/MatchSearchViewModel.cs:260 | todo el cuerpo de `ClearInRoomStatus` dentro de un `if` | 60 | guarda que sale pronto |
| 4 | src/Bastion.Server.Application/Matchmaking/Search/MatchSearchService.cs:65 y 77 | lo que queda de `CancelSearch` y `ConfirmPresence` después de buscar la sesión está dentro de un `if` | 62 | guarda que sale pronto |
| 4 | src/Bastion.Client/Screens/MainMenu/MatchSearchViewModel.cs:268 | todo el cuerpo de `ClearConnectionStatus` dentro de un `if` | 63 | guarda que sale pronto |
| 4 | src/Bastion.Domain/Matchmaking/MatchSearch.cs:81 y 89 | todo el cuerpo de `ReturnToQueue` y de `UndoPairing` dentro de un `if` | 64 | guarda que sale pronto |
| 4 | src/Bastion.Client/Screens/MainMenu/Rooms/PrivateRoomViewModel.cs:674 y 814 | el cuerpo de `RestoreAfterReconnection` y de `ShowForgottenRoom` va dentro de un `if` | 71 | guarda con `return` y luego `await RestoreOwnRoom();` |
| 4 | src/Bastion.Domain/Rooms/WaitingRoom.cs:132-139 | todo el cuerpo de `NoteChanges` va dentro de un `if` | 76 | guarda con `bool isUnchanged` y las dos asignaciones después |
| 4 | src/Bastion.Client/Screens/Matches/BoardInputGate.cs:21-27 | todo el cuerpo de `TrackDialogs` va dentro de un `if` | 79 | guarda `if (!isDialogOpen) { return; }` y luego la asignación |
| 9 | tests/Bastion.Client.Tests/Screens/Matches/TestMatchRefresh.cs:315 | todo el cuerpo de `SettleWhenRebuilt` va dentro de un `if` | 80 | guarda con `return` y luego `_settled.TrySetResult();` |
| 4 | src/Bastion.Client/Screens/Matches/MatchPlayViewModel.cs:723 | todo el cuerpo de `ShowBlockedPawn` va dentro de un `if` | 83 | guarda con `return` y luego el aviso |
| 4 | src/Bastion.Client/Screens/Matches/Scene/BoardScene.cs:126-132 | todo el cuerpo de `ForgetPreviousMatch` va dentro de un `if` | 84 | guarda con `return` y luego `_pawnGlide.Reset();` |

### 5.1.2 · Una lambda no cambia una variable de fuera (18)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 10 | tests/Bastion.Client.Tests/Screens/MainMenu/Settings/TestPasswordChangeViewModel.cs:300, TestSettingsViewModel.cs:127 y 147, tests/Bastion.Client.Tests/Screens/MainMenu/TestTwoFactorSettingsViewModel.cs:289 | lambda que asigna una variable capturada al suscribirse a `AccountLocked` | 12 | un método `HandleAccountLocked` en la clase de prueba que cambie un campo |
| 10 | tests/Bastion.Client.Tests/Screens/MainMenu/TestMainMenuViewModel.cs:408, 437, 451 y 464 | lambda en evento que asigna una variable capturada | 16 | método `Handle…` y campo |
| 10 | tests/Bastion.Server.Application.Tests/Registrations/TestAccountRegistrationService.cs:943 | lambda que asigna sobre el estado capturado | 21 | método que asigne, pasado como grupo de método |
| 10 | tests/Bastion.Client.Tests/Screens/MainMenu/Settings/TestSettingsViewModel.cs:162 y tests/Bastion.Client.Tests/Screens/MainMenu/TestTwoFactorSettingsViewModel.cs:581 | lambda en evento que asigna una variable capturada | 34 | método `HandleSessionEnded` y campo |
| 10 | tests/Bastion.Client.Tests/Screens/MainMenu/Settings/TestProfileEditViewModel.cs:538 | lambda en evento que asigna una variable capturada | 42 | método `HandleSessionEnded` y campo |
| 10 | tests/Bastion.Client.Tests/Screens/MainMenu/Settings/TestProfileEditViewModel.cs:152, 166, 180, 194, 206 y 218 | seis lambdas en evento que cambian una variable capturada | 43 | métodos `Handle…` y campos |
| 9 | tests/Bastion.Server.Application.Tests/Profiles/TestProfilePhotoService.cs:245 | lambda que asigna una variable capturada | 45 | método que asigne un campo, pasado como grupo de método |
| 10 | tests/Bastion.Client.Tests/Screens/MainMenu/Settings/TestProfileEditViewModel.cs:1146 | lambda en evento que asigna una variable capturada | 49 | método `HandleSessionEnded` y campo |
| 10 | tests/Bastion.Client.Tests/Screens/MainMenu/TestMainMenuViewModel.cs:211 | lambda en evento que asigna una variable capturada | 63 | método `HandleOngoingMatchFound` y campo |
| 10 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomDialogs.cs:131, 145 y 158 | lambdas que asignan una variable capturada | 68 | un campo y un método que lo asigne |
| 10 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomDeparture.cs:51 y 63 | lambdas que asignan una variable capturada | 70 | un campo y un método que lo asigne |
| 10 | tests/Bastion.Server.Application.Tests/Rooms/TestPrivateRoomStarts.cs:28, 46 y 58 | lambdas que asignan una variable de fuera | 73 | un campo y un método que lo asigna |
| 10 | tests/Bastion.Server.Application.Tests/Rooms/TestPrivateRoomAbsences.cs:168 y 224 y tests/Bastion.Server.Host.Tests/Sessions/TestNotificationChannelRegistry.cs:520 y 532 | lambdas que asignan una variable de fuera | 75 | un campo y un método que lo asigna |
| 10 | tests/Bastion.Server.Application.Tests/Rooms/TestIdleRooms.cs:73 | lambda que asigna una variable de fuera | 76 | un campo y un método que lo asigna |
| 10 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomButtons.cs:57, TestPrivateRoomDeparture.cs:112 y TestRoomInvitationViewModel.cs:404, 417 y 550 | lambdas que asignan una variable de fuera | 77 | un campo y un método que lo asigna |
| 10 | tests/Bastion.Client.Tests/Screens/Matches/TestMatchConnectionViewModel.cs:195 | lambda que asigna `hasSessionEnded` | 79 | un campo y un método `HandleSessionEnded` |
| 10 | tests/Bastion.Client.Tests/Screens/Matches/TestMatchPlayCatchUp.cs:137 y TestMatchRefresh.cs:240 y 252 | lambdas que asignan una variable de fuera | 80 | un campo y un método `Handle…` |
| 10 | tests/Bastion.Client.Tests/Screens/Matches/TestMatchPlayCatchUp.cs:434, TestMatchPlayViewModel.cs:483 y TestMatchRefresh.cs:294 | lambdas que asignan una variable de fuera | 85 | un campo y un método que lo asigna |

### `return` con una operación, un `?:`, un cast o una llamada dentro de otra (acuerdo del equipo) (18)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 5 | src/Bastion.Client/Screens/MainMenu/Security/TwoFactorSettingsViewModel.cs:721 y src/Bastion.Client/Screens/TwoFactorCountdown.cs:62 | `return` con un `?:` | 38 | el valor del `?:` en una variable y `return` de la variable |
| 5 | src/Bastion.Client/Screens/MainMenu/Security/TwoFactorSettingsViewModel.cs:851 | `return` con un `?:` en `ChooseExhaustedMessage` | 40 | el valor del `?:` en una variable y `return` de la variable |
| 5 | src/Bastion.Client/Screens/MainMenu/Settings/ProfileEditViewModel.cs:458 | `return` con un `?:` en `DescribeLoadRejection` | 42 | el valor del `?:` en una variable y `return` de la variable |
| 5 | src/Bastion.Client/Platform/ImageSizeReader.cs:31 y 42 | `return Lookup.Found(new ImageSize(…))`, un `new` dentro de la llamada | 44 | el `new` en una variable y `return Lookup.Found(size)` |
| 5 | src/Bastion.Client/Platform/ImageSize.cs:13 | multiplicación dentro del `return` | 44 | `long pixelCount = Width * Height;` antes del `return` |
| 5 | src/Bastion.Client/Platform/JpegSegments.cs:57 y src/Bastion.Domain/Profiles/PngChunks.cs:55 y 82 | aritmética dentro del `return` | 45 | la suma o la resta en una variable antes del `return` |
| 5 | src/Bastion.Domain/Profiles/PngChunks.cs:65 y 70 | `return HasType(chunks, _dataStart.AsSpan(LengthSize))`, una llamada dentro de otra | 45 | el tipo en una variable antes del `return` |
| 5 | src/Bastion.Client/Screens/MainMenu/Profile/SharedMatchRowViewModel.cs:67 | `?:` dentro del `return` de `DescribeResult` | 53 | el texto en una variable y `return` de la variable |
| 9 | tests/Bastion.Client.Tests/Fakes/ManualTimeProvider.cs:26 | suma dentro del `return` | 60 | la hora corregida en una variable |
| 5 | src/Bastion.Client/Screens/MainMenu/Rooms/JoinRoomDialogViewModel.cs:148 | `return` con `?:` | 68 | una guarda y dos `return` simples |
| 5 | src/Bastion.Server.Host/Rooms/RoomService.cs:112 | `return` con `GetUtcNow()` dentro de la llamada a `JoinRoom` | 72 | guardar `DateTime now = GetUtcNow();` antes |
| 5 | src/Bastion.Server.Application/Rooms/PrivateMatchCreator.cs:41, 71 y 119 | `return` con una llamada dentro de otra | 73 | guardar antes `Match match = savedMatch.GetValue();` y `MatchFormat format = ToFormat(room);` |
| 5 | src/Bastion.Domain/Rooms/RoomMember.cs:32 | suma dentro del `return` | 75 | `DateTime? graceEnd = DisconnectedAt + RoomPolicy.ReconnectionGrace;` antes |
| 5 | src/Bastion.Domain/Rooms/WaitingRoom.cs:143 | suma dentro del `return` | 76 | `DateTime? idleAt = _unchangedSince + RoomPolicy.IdleLimit;` antes |
| 5 | src/Bastion.Client/Screens/Matches/MatchPlayViewModel.cs:495 | suma dentro del `return` de `IsNextMove` | 80 | `int followingMoveNumber = NextMoveNumber + SingleMove;` antes |
| 5 | src/Bastion.Client/Screens/Matches/MatchPlayViewModel.cs:540 | `?:` dentro del `return` de `CountTurnsUntil` | 83 | una guarda y dos `return` simples |
| 9 | tests/Bastion.Domain.Tests/Matches/TestTurnPolicy.cs:47 | dos operaciones dentro del `return new BoardCoordinates(…)` | 83 | `columnIndex` y `rowIndex` en variables antes |
| 5 | src/Bastion.Client/Screens/Matches/Scene/PawnGlide.cs:49 | cast dentro de la llamada del `return` | 84 | `float glideProgress = (float)progress;` antes |

### 2.12.2 · El manejador se llama `Handle` y el nombre del evento (17)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestRoomInvitationViewModel.cs:617 | manejador de evento `RecordTitle` | 14 | `HandlePropertyChanged` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Settings/TestSettingsViewModel.cs:328 | manejador `RecordLogoutsAsked` sin `Handle` y el evento | 19 | `HandleLogoutStarted` |
| 9 | tests/Bastion.Client.Tests/Controls/TestInputChain.cs:110 | manejador `CountCommit` sin `Handle` y el evento | 20 | `HandleCommitted` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Settings/TestPasswordChangeViewModel.cs:398 | manejador `RecordLostOutcome` sin `Handle` y el evento | 29 | `HandleOutcomeLost` |
| 7 | src/Bastion.Client/Screens/Login/LoginCodeViewModel.cs:292 y src/Bastion.Client/Screens/MainMenu/Security/TwoFactorSettingsViewModel.cs:875 | manejador `HandleCountdownTick` del evento `Ticked` | 38 | `HandleCountdownTicked` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/TestTwoFactorSettingsViewModel.cs:1728 | manejador `RecordChange` del evento `PropertyChanged` | 40 | `HandlePropertyChanged` |
| 7 | src/Bastion.Client/Screens/MainMenu/Settings/ProfileEditViewModel.cs:629 | manejador `HandleContentChanged` del evento `PropertyChanged` | 43 | `HandleContentPropertyChanged` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Settings/TestLanguageSettingsViewModel.cs:203 y 255 | `RecordChange` atiende `PropertyChanged` | 47 | `HandlePropertyChanged` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Profile/TestPlayerCardActionsViewModel.cs:433, 446 y 741 | `RecordChallenge` atiende `ChallengeRequested` | 50 | `HandleChallengeRequested` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Friends/TestFriendsPanelViewModel.cs:301 y tests/Bastion.Client.Tests/Screens/MainMenu/Profile/TestPlayerCardActionsViewModel.cs:746 y 751 | `RecordNoticedFriend`, `RecordFriendshipChange` y `RecordReloadRequest` atienden eventos | 51 | `HandleFriendshipNoticed`, `HandleFriendshipChanged` y `HandleRelationshipOutdated` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Friends/TestFriendsPanelViewModel.cs:178, 266, 281 y 296 | `RecordFriendsChange` atiende `FriendsChanged` | 52 | `HandleFriendsChanged` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Profile/TestPlayerCardViewModel.cs:605 y 1128 | `RecordChange` atiende `PropertyChanged` | 53 | `HandlePropertyChanged` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/History/TestRivalOptionViewModel.cs:44 y 51; TestRivalPickerViewModel.cs:25 y 158 | `RecordChange` y `RecordRequest` atienden eventos | 54 | `HandlePropertyChanged` y `HandleProfileRequested` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomNotices.cs:420 | método que recibe `SessionEnded` sin `Handle` (`CountSessionEnd`) | 69 | `HandleSessionEnded` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomDeparture.cs:297 | método que recibe `SessionEnded` sin `Handle` (`CountSessionEnd`) | 70 | `HandleSessionEnded` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomLostAnswers.cs:623 | método que recibe `RoomGone` sin `Handle` (`CountRoomGone`) | 71 | `HandleRoomGone` |
| 9 | tests/Bastion.Client.Tests/Screens/Matches/TestMatchRefresh.cs:315 | manejador `SettleWhenRebuilt` sin el prefijo `Handle` | 80 | `HandleStateChanged` |

### 12.1.1 · La clase de prueba lleva el nombre de la clase que examina (13)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 9 | tests/Bastion.Client.Tests/Accounts/TestClientVersion.cs:8 | clase de prueba que no lleva el nombre de la clase examinada (`ClientVersionPolicy`) | 17 | `TestClientVersionPolicy` |
| — | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomDialogs.cs:10 | clase de prueba con el nombre de un tema, no de la clase examinada (`PrivateRoomViewModel`) | 68 | dentro de `TestPrivateRoomViewModel`, o un acuerdo que permita partir por tema |
| — | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomNotices.cs:14 | clase de prueba con el nombre de un tema, no de la clase examinada (`PrivateRoomViewModel`) | 69 | dentro de `TestPrivateRoomViewModel`, o un acuerdo que permita partir por tema |
| — | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomDeparture.cs:14 y tests/Bastion.Domain.Tests/Rooms/TestWaitingRoomVersion.cs:7 | clases de prueba con el nombre de un tema, no de la clase examinada | 70 | dentro de `TestPrivateRoomViewModel` y `TestWaitingRoom`, o un acuerdo que permita partir por tema |
| — | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomLostAnswers.cs:13 | clase de prueba con el nombre de un tema, no de la clase examinada | 71 | dentro de `TestPrivateRoomViewModel`, o un acuerdo que permita partir por tema |
| — | tests/Bastion.Server.Application.Tests/Rooms/TestPrivateRoomKicks.cs:8 | clase de prueba con el nombre de un tema, no de la clase examinada | 72 | dentro de `TestPrivateRoomService` o de un `TestRoomRegistry` nuevo, o un acuerdo que permita partir por tema |
| — | tests/Bastion.Server.Application.Tests/Rooms/TestPrivateRoomStarts.cs:13 | clase de prueba con el nombre de un tema, no de la clase examinada | 73 | dentro de `TestPrivateRoomService`, o un acuerdo que permita partir por tema |
| — | tests/Bastion.Server.Application.Tests/Rooms/TestPrivateRoomRaces.cs:9 y TestPrivateRoomSettings.cs:10 | clases de prueba con el nombre de un tema, no de la clase examinada | 74 | dentro de `TestPrivateRoomService`, o un acuerdo que permita partir por tema |
| — | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomAbsences.cs:11, tests/Bastion.Domain.Tests/Rooms/TestWaitingRoomAbsences.cs:7 y tests/Bastion.Server.Application.Tests/Rooms/TestPrivateRoomAbsences.cs:10 | clases de prueba con el nombre de un tema, no de la clase examinada | 75 | dentro de la clase de prueba de cada tipo, o un acuerdo que permita partir por tema |
| — | tests/Bastion.Domain.Tests/Rooms/TestWaitingRoomIdleness.cs:7 y tests/Bastion.Server.Application.Tests/Rooms/TestIdleRooms.cs:8 | clases de prueba con el nombre de un tema, no de la clase examinada | 76 | dentro de `TestWaitingRoom` y de la prueba de `RoomKeeper`, o un acuerdo que permita partir por tema |
| — | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomButtons.cs:10, TestPrivateRoomControls.cs:10 y TestPrivateRoomTexts.cs:12, tests/Bastion.Domain.Tests/Rooms/TestWaitingRoomStart.cs:7 y tests/Bastion.Server.Application.Tests/Rooms/TestPrivateRoomEntries.cs:12 | clases de prueba con el nombre de un tema, no de la clase examinada | 77 | dentro de la clase de prueba de cada tipo, o un acuerdo que permita partir por tema |
| — | tests/Bastion.Client.Tests/Screens/Matches/TestMatchPlayCatchUp.cs:20 y TestMatchRefresh.cs:16 | clases de prueba con el nombre de un tema, no de la clase examinada | 80 | dentro de `TestMatchPlayViewModel` y `TestMatchConnectionViewModel`, o un acuerdo que permita partir por tema |
| — | tests/Bastion.Client.Tests/Screens/Matches/TestSkippedTurn.cs:15 y tests/Bastion.Domain.Tests/Matches/TestBlockedPlayers.cs:10 | clases de prueba con el nombre de un tema, no de la clase examinada | 83 | dentro de `TestMatchPlayViewModel` y `TestMatch`, o un acuerdo que permita partir por tema |

### 2.1.4 · Un `bool` empieza con `is`, `are`, `has`, `can` o `should` (13)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 9 | tests/Bastion.Client.Tests/Fakes/FakeTwoFactorClient.cs:51 | `bool WasDisabledByEmail`, prefijo que no está en la lista | 08 | `IsDisabledByEmail` |
| 7 | src/Bastion.Client/Screens/MainMenu/Security/TwoFactorSettingsViewModel.cs:103 y 114 | propiedades `bool` `OffersEmailCode` y `OffersAuthenticator` sin prefijo de la lista | 10 | `IsEmailCodeOffered` e `IsAuthenticatorOffered` |
| 6 | src/Bastion.Server.Host/Sessions/NotificationSubscription.cs:106 | `bool wasClosing`, prefijo que no está en la lista | 13 | `bool isCloseRequested` |
| 9 | tests/Bastion.Client.Tests/Fakes/FakeRegistrationClient.cs:23 | `bool HoldsRequests` sin prefijo de la lista | 24 | `ShouldHoldRequests` |
| 7 | src/Bastion.Client/Screens/MainMenu/Security/TwoFactorSettingsViewModel.cs:168 | propiedad `bool ShowsChangeButton` sin prefijo de la lista | 35 | `IsChangeButtonShown` |
| 6 | src/Bastion.Server.Application/Accounts/Login/LoginService.cs:272 | `bool hadTwoFactor`, prefijo que no está en la lista | 36 | `isTwoFactorExpected` |
| 7 | src/Bastion.Client/Screens/MainMenu/MainMenuViewModel.cs:300 y src/Bastion.Client/Screens/MainMenu/Profile/PlayerCardActionsViewModel.cs:161 | `bool wasOffline` y `bool wasRequestButtonShown`, prefijo que no está en la lista | 51 | `isReconnection` e `isReplacingRequestButton` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Friends/TestFriendsPanelViewModel.cs:44 | `bool _haveFriendsChanged`, prefijo que no está en la lista | 52 | `_isFriendsChangeReported` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/TestMatchSearchViewModel.cs:82, 86 y 87 | campos `bool` con `was` y `could` | 61 | `_isSearchingWhenObserved`, `_isDialogOpenWhenObserved` y `_canConfirmWhenObserved` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/TestMatchSearchViewModel.cs:84-85 | campos `bool` con `_could…` (`_couldStartWhenObserved`, `_couldCancelWhenObserved`) | 67 | `_canStartWhenObserved` y `_canCancelWhenObserved` |
| 9 | tests/Bastion.Client.Tests/Fakes/FakeRoomClient.cs:50 | propiedad `bool?` sin prefijo (`SentReady`) | 68 | `IsSentReady` |
| 7 | src/Bastion.Client/Screens/MainMenu/Rooms/PrivateRoomViewModel.cs:1026-1027 | variables `bool` con `was…` (`wasHost`, `wasAlone`) | 69 | `isPreviousHost` e `isPreviouslyAlone` |
| 10 | tests/Bastion.Client.Tests/Screens/Matches/TestMatchPlayCatchUp.cs:433 y TestMatchPlayViewModel.cs:482 | `bool` con prefijo que no está en la lista: `wasBusyWhenTold` y `wasSending` | 85 | `isBusyWhenTold` e `isSending` |

### 4.4 · Código y constantes repetidos (4.4.1 y 4.4.2) (11)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 2 | src/Bastion.Domain/Accounts/Account.cs:402 y :413 | HasResetPeriodPassed y HasTwoFactorPeriodPassed tienen el mismo cuerpo con otra fecha | 03 | un solo método privado que recibe la fecha |
| 3 | src/Bastion.Client/Screens/MainMenu/Security/TwoFactorSettingsViewModel.cs:786-808 y src/Bastion.Client/Screens/Login/LoginCodeViewModel.cs:409-431 | `ShowEmailCodeSent` y `ShowEmailCodeNotSent` están copiados en los dos view model | 10 | una clase del cliente con el origen del código, si ya se envió uno y los dos métodos; cada view model la usa y muestra el aviso que devuelve |
| 2 | src/Bastion.Server.Adapters/Persistence/UnitOfWork.cs:150-170 | `RunInTransaction<TResult>` copia el cuerpo de `RunInTransaction(Action)` | 12 | la versión con `Action` llama a la otra con un `Func<bool>` y un privado `CompleteWork` |
| 2 | src/Bastion.Server.Application/Rooms/Invitations/FriendInvitationService.cs:109-113 y Rooms/PrivateRoomService.cs:124-128 | `PlayFromThisDevice` escrito igual en dos clases (y sus dos renglones en `MatchSearchService`) | 14 | un solo método compartido |
| 3 | src/Bastion.Client/Screens/MainMenu/SearchChoiceSheetViewModel.cs:32 y 95 | la pausa de medio segundo y `Cancel()` repiten lo de `RivalPickerViewModel` (y después `RoomInvitationViewModel`) | 60 | una clase `AnswerPause` que usen las tres ventanas |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/TestMatchSearchViewModel.cs:1166 y 1178 | dos pruebas con el mismo cuerpo que las de :1234 y :1314, del commit 63 | 67 | quitar las dos pruebas nuevas |
| 3 | src/Bastion.Client/Screens/MainMenu/Rooms/Invitations/RoomInvitationViewModel.cs:57 y 216 y src/Bastion.Client/Screens/MainMenu/Rooms/PrivateRoomViewModel.cs:103 y 960 | la pausa de medio segundo y su pregunta, escritas otra vez en dos ventanas | 68 | una clase `AnswerPause` que usen todas |
| 3 | src/Bastion.Client/Screens/MainMenu/Rooms/PrivateRoomViewModel.cs:30, 31 y 105 | tres intentos cada dos segundos, otra vez además de `MatchSearchViewModel.cs:19 y 75` | 70 | una clase del cliente con las dos constantes |
| 2 | src/Bastion.Domain/Rooms/WaitingRoom.cs:292-294 y 309-311 | los mismos tres renglones al sacar al anfitrión y a un miembro | 72 | un método privado `TakeOut(int accountId)` |
| 2 | src/Bastion.Server.Application/Rooms/PrivateMatchCreator.cs:90-106 | `FindSavedMatch` repite el de `RankedMatchCreator.cs` | 73 | una clase de Application, por ejemplo `SavedMatchFinder` |
| 2 | src/Bastion.Server.Application/Matches/Abandonment/MatchAbandonmentService.cs:122-124 y src/Bastion.Server.Application/Matches/Closure/MatchCloser.cs:88-90 | los mismos tres renglones para pasar el turno y guardar la salida | 83 | un método `SaveDeparture(Match match)` en `IMatchCloser` |

### 2.1.5 · Las variables y los parámetros son sustantivos (10)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 6 | src/Bastion.Server.Host/Accounts/AccountService.cs:143 | el parámetro `Action abandonLogIn` es un verbo | 12 | `private void AbandonQuietly(Action abandonment)` |
| 6 | src/Bastion.Server.Host/Sessions/NotificationSubscription.cs:21 y 31 | campo y parámetro con un delegado nombrados con verbo (`closeChannel`) | 13 | `channelCloser` y `_channelCloser` |
| 7 | src/Bastion.Client/Screens/MainMenu/OngoingMatchCard.cs:20 y OngoingMatchDialogView.cs:12 y 31 | parámetro con un delegado nombrado con verbo (`handleReturn`) | 16 | `returnHandler` |
| 9 | tests/Bastion.Client.Tests/Screens/Registration/TestRegistrationViewModel.cs:1281 | `Task check`, un dato con nombre de acción | 24 | `pendingCheck` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Settings/TestPasswordChangeViewModel.cs:128 y 144 | `Task save`, un dato con nombre de acción | 33 | `pendingSave` |
| 7 | src/Bastion.Client/Screens/MainMenu/Security/TwoFactorSettingsViewModel.cs:704 | parámetro `Action showChange`, con nombre de verbo | 35 | `changeNotice` o `completion` |
| 7 | src/Bastion.Client/Platform/JpegSegments.cs:22 | parámetro delegado `isWantedMarker`, que se lee como pregunta | 44 | `markerFilter` |
| 9 | tests/Bastion.Server.Application.Tests/Accounts/TestLoginService.cs:1267 y TestTwoFactorSettingsService.cs:988 | parámetros `Action enterWrongCode` y `Action startStep`, con nombre de verbo | 58 | `wrongCodeEntry` y `stepStart` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/PrivateRoomBench.cs:88 | parámetro delegado `isDone`, que no es un sustantivo | 71 | `endCondition` |
| 7 | src/Bastion.Client/Screens/Matches/Connection/MatchConnectionViewModel.cs:332-333 | parámetros con un delegado nombrados con verbo: `applyAnswer` y `reportFailure` | 80 | `answerHandler` y `failureReporter` |

### 2.2.3 · Una acción que devuelve `bool` lo dice en su nombre (acuerdo del equipo) (10)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 9 | tests/Bastion.Client.Tests/Controls/TestSingleLineInput.cs:74 | PasteProbe.Paste hace una acción y devuelve un bool que su nombre no dice | 01 | void Paste(string) y una propiedad IsPasteCanceled |
| 6 | src/Bastion.Domain/Accounts/Account.cs:265 | RecordFailedTwoFactorCode es una acción que devuelve si además contó como inicio de sesión fallido | 03 | void, y una pregunta sobre el estado después |
| 6 | src/Bastion.Server.Application/Accounts/Passwords/IPasswordVerifier.cs:7 y PasswordVerifier.cs:33 | `bool CheckPassword(…)` verifica una contraseña y no usa `Verify` | 12 | `bool VerifyPassword(Account account, PasswordAttempt attempt)` |
| 6 | src/Bastion.Server.Host/Sessions/INotificationChannelRegistry.cs:11 y NotificationChannelRegistry.cs:89 | `bool RegisterChannel(…)` es una acción y su nombre no dice qué significa el `bool` | 13 | `bool TryRegisterChannel(…)`, o `void` y preguntar con `HasNotificationChannel` |
| 7 | src/Bastion.Client/Screens/MainMenu/MainMenuView.cs:242 | acción que cierra un diálogo y devuelve `bool` (`CloseMatchSearchDialog`, hoy `HandleMatchSearchEscape`) | 16 y 60 | pregunta `HasOpen…Dialog()` y acción `void` |
| 7 | src/Bastion.Client/Screens/MainMenu/MainMenuView.cs:219 | `CloseProfileDialog` es una acción que devuelve un `bool` que su nombre no dice | 54 | una pregunta aparte y el cierre en un método `void` |
| 7 | src/Bastion.Client/Screens/MainMenu/Rooms/PrivateRoomViewModel.cs:742 | `RequestStart` es una acción que devuelve un `bool` que su nombre no dice | 69 | `TryRequestStart` |
| 7 | src/Bastion.Client/Screens/MainMenu/Rooms/PrivateRoomViewModel.cs:697 y 709 | `LeaveUntilAnswered` y `RequestLeave` son acciones que devuelven un `bool` que su nombre no dice | 70 | `TryLeave` y `TryRequestLeave` |
| 6 | src/Bastion.Server.Application/Rooms/RoomKeeper.cs:278 | `RestoreSettings` cambia las opciones y devuelve un `bool` que su nombre no dice | 74 | `TryRestoreSettings` |
| 10 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestRoomInvitationViewModel.cs:565 | `EndShownChallengeAndWait` hace una acción y devuelve un `bool` que su nombre no dice | 77 | método `void` y leer `IsToastVisible` aparte |

### 12.3.2 · Una aserción por prueba (9)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 11 | tests/Bastion.Server.Application.Tests/Accounts/TestPasswordVerifier.cs:92 y 181 | dos aserciones: `Assert.Single` para sacar el acceso y `Assert.Equal` | 12 | `AccessLogs.Single()` antes de la aserción |
| 11 | tests/Bastion.Server.Application.Tests/Sessions/TestSessionExpiryService.cs:70, 81, 92 y 103 | `Assert.Single` para extraer y otra aserción | 15 | leer `AccessLogs[0]` y una sola aserción |
| 11 | tests/Bastion.Client.Tests/Screens/MainMenu/TestMainMenuViewModel.cs:364 | `Assert.Single` dentro de `Assert.Equal` | 16 | comparar con un arreglo esperado |
| 11 | tests/Bastion.Server.Application.Tests/Accounts/TestLoginService.cs:137, 148 y 159; tests/Bastion.Server.Application.Tests/Accounts/TestGuestEntryService.cs:101 y 112 | `Assert.Single` más otra aserción en la misma prueba | 18 | sacar el registro con `.Single()` y dejar una aserción |
| 11 | tests/Bastion.Server.Application.Tests/Matchmaking/TestRankedMatchCreator.cs:298-299 | `Assert.Single` y en seguida `Assert.Equal` | 64 | comparar con una lista esperada |
| 11 | tests/Bastion.Server.Application.Tests/Rooms/TestPrivateRoomStarts.cs:158 | `Assert.Single` dentro de `Assert.Equal`, dos aserciones | 73 | sacar los números con `Select` a una variable y comparar la lista |
| 11 | tests/Bastion.Domain.Tests/Rooms/TestWaitingRoomAbsences.cs:53-55 y tests/Bastion.Server.Host.Tests/Rooms/TestRoomTranslator.cs:30 | `Assert.Single` más otra aserción | 75 | comparar la lista con un `Assert.Equal`, o `Assert.Contains` con la condición |
| 11 | tests/Bastion.Server.Application.Tests/Rooms/TestIdleRooms.cs:32 | `Assert.Single` dentro de `Assert.Equal`, dos aserciones | 76 | sacar con `Select` cuántos jugadores tiene cada sala y comparar la lista |
| 11 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestRoomSettingsSheetViewModel.cs:147-148, tests/Bastion.Domain.Tests/Rooms/TestWaitingRoom.cs:274, tests/Bastion.Server.Application.Tests/Rooms/TestFriendInvitationService.cs:457 y TestPrivateRoomEntries.cs:72 | `Assert.Single` más otra aserción | 77 | comparar la lista completa con un `Assert.Equal` |

### 5.1.1 · Lambdas cortas y guardadas en una variable (9)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 5 | src/Bastion.Server.Adapters/Persistence/Repositories/SessionRepository.cs:55 | consulta de EF con dos condiciones unidas con `&&` | 13 | un `.Where` con la primera y `.Any` con la segunda |
| 5 | src/Bastion.Server.Adapters/Persistence/Repositories/SessionRepository.cs:47 | consulta de EF con dos condiciones unidas con `&&` | 15 | un `.Where` por condición |
| 10 | tests/Bastion.Client.Tests/Channels/TestWatchedServiceChannel.cs:86, 94 y 159 | lambda escrita dentro de la llamada a un método propio | 16 | guardarla antes en una variable `Action` o `Func` |
| 5 | src/Bastion.Client/Screens/Registration/RegistrationView.cs:632, 667 y 702; src/Bastion.Client/Screens/Registration/EmailVerificationView.cs:247 | lambda pasada directo a `AddChoice`, que es un método propio | 20 | guardarla antes en una variable `EventHandler` |
| 5 | src/Bastion.Client/Screens/MainMenu/Profile/PlayerCardActionsViewModel.cs:199 y 210 | lambda pasada directo a `RunFriendCall` | 50 | guardarla antes en una variable `Func<FriendRelationship>` |
| 10 | tests/Bastion.Domain.Tests/Rooms/TestWaitingRoomVersion.cs:32 a 78, 96 y 102 | lambda pasada directo a `CheckVersionRises` | 70 | guardarla antes en una variable `Action<WaitingRoom>` |
| 10 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/PrivateRoomBench.cs:85 y TestPrivateRoomLostAnswers.cs:542 | lambda pasada directo a `WaitUntil` | 71 | guardarla antes en una variable `Func<bool>` con nombre |
| 10 | tests/Bastion.Domain.Tests/Rooms/TestWaitingRoomVersion.cs:84 y 90 | lambda pasada directo a `CheckVersionRises` | 75 | guardarla antes en una variable `Action<WaitingRoom>` |
| 10 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomLostAnswers.cs:555 | lambda pasada directo a `WaitUntil` | 77 | guardarla antes en una variable `Func<bool>` |

### 5.3.1 · La consulta se guarda antes de convertirla, con un operador por renglón (9)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 5 | src/Bastion.Server.Application/Accounts/Login/LoginService.cs:172 | consulta y materialización en la misma instrucción: [.. accountSanctions.Where(…)] | 02 | IEnumerable<Sanction> currentSanctions = …; y en otro renglón [.. currentSanctions] |
| 5 | src/Bastion.Server.Host/Sessions/NotificationChannelRegistry.cs:205 | dos operadores de LINQ en un renglón | 27 | un operador por renglón |
| 5 | src/Bastion.Client/Screens/MainMenu/Settings/ProfileEditDialogView.cs:71 | consulta convertida en colección en la misma instrucción | 42 | la consulta en una variable `IEnumerable<T>` y `[.. consulta]` en otra instrucción |
| 9 | tests/Bastion.Client.Tests/Platform/TestImageFileCheck.cs:29 | consulta de dos pasos escrita en un renglón y convertida en arreglo en la misma instrucción | 45 | la consulta en una variable `IEnumerable<byte>` y el arreglo en otra instrucción |
| 5 | src/Bastion.Client/Screens/MainMenu/History/MatchHistoryRowViewModel.cs:16 | consulta convertida en colección en la misma instrucción | 54 | la consulta en una variable `IEnumerable<string>` y `[.. consulta]` en otra instrucción |
| 5 | src/Bastion.Server.Application/Matchmaking/Pool/MatchmakingPool.cs:197 | consulta escrita en el encabezado del `foreach` | 64 | la consulta en una variable `IEnumerable<MatchSearch>` |
| 5 | src/Bastion.Client/Screens/MainMenu/Rooms/JoinRoomDialogViewModel.cs:166 | consulta convertida en colección en el mismo `return` | 68 | la consulta en una variable `IEnumerable<string>` y `[.. codeWords]` en el `return` |
| 9 | tests/Bastion.Domain.Tests/Matches/TestTurnPolicy.cs:42 | consulta convertida a colección en la misma instrucción | 83 | guardar la consulta en `IEnumerable<Wall> walls` y luego `return [.. walls];` |
| 9 | tests/Bastion.Client.Tests/Screens/Matches/TestMatchPlayCatchUp.cs:538 | consulta convertida a colección en la misma instrucción | 85 | guardar la consulta en `IEnumerable<RejoinedPlayer>` y luego `[.. …]` |

### 2.11.1 · Las propiedades son sustantivos o adjetivos (7)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 9 | tests/Bastion.Client.Tests/Fakes/FakeTwoFactorClient.cs:49 | propiedad `WhileSendingEmailCode`, que no es sustantivo ni adjetivo | 08 | `WorkDuringEmailCodeDelivery` |
| 9 | tests/Bastion.Server.Application.Tests/Fakes/FakeUnitOfWork.cs:87 | propiedad `WhenSaving`, que no es sustantivo ni adjetivo | 30 | `SaveObserver` o `ActionWhenSaving` |
| 9 | tests/Bastion.Client.Tests/Fakes/FakeTwoFactorClient.cs:29 | propiedad `WhileReadingStatus`, que no es sustantivo ni adjetivo | 34 | `WorkDuringStatusRead` |
| 9 | tests/Bastion.Client.Tests/Fakes/FakeTwoFactorClient.cs:33 | propiedad `WhileCheckingPassword`, que no es sustantivo ni adjetivo | 35 | `WorkDuringPasswordCheck` |
| 9 | tests/Bastion.Server.Application.Tests/Fakes/FakeAccountRepository.cs:28 | propiedad `WhenLocking`, que no es sustantivo ni adjetivo | 37 | `WorkDuringLock` |
| 9 | tests/Bastion.Client.Tests/Fakes/FakeTwoFactorClient.cs:41 | propiedad `WhileCheckingCode`, que no es sustantivo ni adjetivo | 40 | `WorkDuringCodeCheck` |
| 9 | tests/Bastion.Server.Application.Tests/Fakes/FakeUnitOfWork.cs:83 | propiedad `WhenConfirmed`, que no es sustantivo ni adjetivo | 48 | `WorkAfterConfirmation` |

### 2.11.4 · Propiedades calculadas con `=>` (2.11.4 y un acuerdo del equipo) (7)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 6 | src/Bastion.Server.Host/Sessions/NotificationSubscription.cs:49 | `public int AccountId => Session.AccountId;` en el servidor | 13 | `public int GetAccountId()` o pedir `Session.AccountId` |
| 6 | src/Bastion.Server.Host/Sessions/PlayerDevices.cs:13 y 15 | propiedades con `=>` en el servidor (`IsEmpty`, `Devices`) | 14 | `bool IsEmpty()` y `ListDevices()` |
| 7 | src/Bastion.Client.Networking/Notifications/NotificationClient.cs:48 y 50 | propiedades que calculan su valor (`IsConnected`, `ConnectionNumber`) | 16 | métodos `IsConnected()` y `GetConnectionNumber()` |
| 9 | tests/Bastion.Client.Tests/Fakes/FakeTwoFactorClient.cs:21 y 23 | propiedades con `=>` en un doble de prueba (`EnablingAbandoned`, `DisablingAbandoned`) | 38 y 41 | `get { return …; }` |
| 9 | tests/Bastion.Server.Host.Tests/TestPeriodicReviewService.cs:64 | `ReviewCount => Volatile.Read(…)` en un doble de prueba | 65 | un método `GetReviewCount()` |
| 6 | src/Bastion.Domain/Rooms/RoomMember.cs:28 y src/Bastion.Server.Host/Sessions/NotificationSubscription.cs:53 | propiedades con `=>` en el dominio y el servidor (`IsAway`, `IsClosing`) | 75 | métodos `IsAway()` e `IsClosing()` |
| 7 | src/Bastion.Client/Screens/Navigator.cs:94 | propiedad calculada `HasOpenDialog` con `=>` fuera de un view model | 79 | un método `HasOpenDialog()` |

### 3.2.1 · Renglón en blanco antes y después de un campo de varios renglones (7)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 9 | tests/Bastion.Server.Host.Tests/Sessions/TestNotificationChannelRegistry.cs:124 | campo de varios renglones sin línea en blanco antes | 14 | línea en blanco antes de `_personalNotificationTypes` |
| 5 | src/Bastion.Client/Screens/Login/LoginView.cs:28 | constante de varios renglones sin renglón en blanco antes | 19 | renglón en blanco antes de `LanguagePickerRightOffset` |
| 5 | src/Bastion.Client/Screens/MainMenu/Profile/PlayerCardView.cs:22 | constante de dos renglones sin renglón en blanco antes ni después | 53 | un renglón en blanco arriba de `NicknameWidth` y otro arriba de `HeaderGapCount` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomDialogs.cs:13 | campo de dos renglones pegado al de arriba | 68 | un renglón en blanco antes |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomNotices.cs:22 y 26 | campos de dos renglones pegados al de arriba | 69 | un renglón en blanco antes de cada uno |
| 9 | tests/Bastion.Client.Tests/Screens/Matches/TestWallPlacementViewModel.cs:32 | campo de dos renglones sin renglón en blanco antes | 79 | un renglón en blanco antes de `_moveNotificationWait` |
| 9 | tests/Bastion.Server.Application.Tests/Matches/TestMatchMoveService.cs:58 | campo de tres renglones sin renglón en blanco antes | 85 | un renglón en blanco antes de `_secondOfFour` |

### 3.4.2 · Las colecciones se crean con `[]` (7)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 9 | tests/Bastion.Client.Tests/Fakes/InputVisualFactory.cs:26 y :29 | dos colecciones creadas con new List<string> { … } y new ObservableCollection<…>() | 01 | List<string> wrappedLines = [string.Empty]; y ObservableCollection<…> children = []; |
| 9 | tests/Bastion.Domain.Tests/Profiles/TestProfilePhotoPolicy.cs:65 | arreglo vacío creado con `Array.Empty<byte>()` | 49 | `byte[] emptyChunk = [];` y pasar la variable |
| 5 | src/Bastion.Client/Screens/MainMenu/Profile/PlayerCardActionsViewModel.cs:29 | conjunto creado con `new HashSet<FriendshipRejection> { … }` | 51 | campo `HashSet<FriendshipRejection>` creado con `[a, b]` |
| 5 | src/Bastion.Server.Application/Matchmaking/Pool/MatchmakingDispatcher.cs:53 | `var creations = new List<Task>();` | 65 | `List<Task> creations = [];` |
| 9 | tests/Bastion.Client.Tests/Fakes/FakeRoomClient.cs:46 | colección creada con `new()` (`LeaveFailures`) | 70 | `[]` |
| 9 | tests/Bastion.Client.Tests/Fakes/FakeRoomClient.cs:28 | colección creada con `new()` (`RequestFailures`) | 71 | `[]` |
| 9 | tests/Bastion.Domain.Tests/Matches/TestWallPolicy.cs:313 | lista vacía creada con `new List<Wall>()` | 83 | `List<Wall> walls = [];` |

### 2.1.2 · Las colecciones van en plural (5)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 9 | tests/Bastion.Server.Application.Tests/Accounts/TestPasswordChangeService.cs:59 y tests/Bastion.Server.Host.Tests/Sessions/TestNotificationChannelRegistry.cs:118 y 120 | arreglos en singular (`_otherSessionOnly`, `_playerSessionOnly`, `_missingSessionOnly`) | 13 | `_otherSessionIds`, `_playerSessionIds`, `_missingSessionIds` |
| 9 | tests/Bastion.Server.Host.Tests/Sessions/TestNotificationChannelRegistry.cs:119 | arreglo en singular `_secondDeviceSessionOnly` | 14 | `_secondDeviceSessionIds` |
| 9 | tests/Bastion.Server.Application.Tests/Sessions/TestSessionExpiryService.cs:40 | arreglo en singular `_expiredSessionOnly` | 15 | `_expiredSessionIds` |
| 9 | tests/Bastion.Server.Application.Tests/Sessions/TestLogoutService.cs:27 | arreglo con nombre en singular (`_closedSessionOnly`) | 19 | `_closedSessionIds` |
| 9 | tests/Bastion.Server.Application.Tests/Registrations/TestAccountRegistrationService.cs:64-65 | arreglos con nombre en singular (`_preferredLanguageField`, `_termsLanguageField`) | 24 | `_preferredLanguageFields` y `_termsLanguageFields` |

### 9.4.1 · `ThrowIfNull` en los miembros públicos (4)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 1 | src/Bastion.Domain/Accounts/GuestPolicy.cs:52 | `IsGuestNickname` público sin `ThrowIfNull` | 26 | `ArgumentNullException.ThrowIfNull(nickname);` |
| 1 | src/Bastion.Domain/Profiles/ProfilePhotoPolicy.cs:17 y 23 | `IsValidPhoto` y `Rebuild` no comprueban su parámetro; lo hace un método privado | 45 | `ThrowIfNull` en los dos métodos públicos |
| 1 | src/Bastion.Client/Screens/Matches/Scene/BoardSceneLayout.cs:62 | `IsPawnHit` público sin revisar `pawnSquare` | 79 | `ArgumentNullException.ThrowIfNull(pawnSquare);` al inicio |
| 1 | src/Bastion.Client/Screens/Matches/Scene/BoardScene.cs:44 | el constructor no revisa `timeProvider` | 84 | `ArgumentNullException.ThrowIfNull(timeProvider);` al inicio |

### 9.4.3 · Ningún método declara un retorno anulable (4)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 11 | tests/Bastion.Server.Application.Tests/Rooms/TestPrivateRoomKicks.cs:166 | `RecordJoin` declara un retorno anulable | 72 | `Assert.Throws<T>` donde se mira la falla y un método `void` donde solo se provoca |
| 10 | tests/Bastion.Server.Application.Tests/Rooms/TestPrivateRoomStarts.cs:246 | `RecordStart` declara un retorno anulable | 73 | `Assert.Throws<T>` donde se mira la falla y un método `void` donde solo se provoca |
| 11 | tests/Bastion.Server.Application.Tests/Rooms/TestPrivateRoomRaces.cs:101 y TestPrivateRoomSettings.cs:118 y 123 | `RecordJoin` y `RecordChange` declaran un retorno anulable | 74 | `Assert.Throws<T>` donde se mira la falla y un método `void` donde solo se provoca |
| 11 | tests/Bastion.Server.Application.Tests/Rooms/TestPrivateRoomEntries.cs:112 | `RecordJoinRejection` declara un retorno anulable | 77 | `RoomRejection GetJoinRejection()` con `Assert.Throws` |

### 2.14.4 · Los métodos propios no llevan `Async` (3)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 9 | tests/Bastion.Server.Host.Tests/Sessions/TestSessionExpiryBackgroundService.cs:132 | método propio `StartTimerAsync` | 15 | `StartTimer` |
| 9 | tests/Bastion.Server.Host.Tests/Rooms/TestRoomAbsenceReviewService.cs:97 | método propio `StartTimerAsync` | 75 | `StartTimer` |
| 9 | tests/Bastion.Server.Host.Tests/Rooms/TestRoomIdlenessReviewService.cs:97 | método propio `StartTimerAsync` | 76 | `StartTimer` |

### 3.5.1 · Cómo partir una instrucción en varios renglones (3)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 5 | src/Bastion.Server.Host/Sessions/PlayerConnector.cs:57 | el `+` queda al final del renglón | 13 | el `+` al inicio del renglón siguiente |
| 2 | tests/Bastion.Server.Application.Tests/Rooms/TestPrivateRoomService.cs:91-92 y TestFriendInvitationService.cs:89-90 | todos los argumentos juntos en el renglón que continúa | 14 | un argumento por renglón |
| 9 | tests/Bastion.Server.Application.Tests/Registrations/TestAccountRegistrationService.cs:84 | seis argumentos juntos debajo del paréntesis | 21 | un argumento por renglón |

### 6.2 · Orden de los miembros de una clase (3)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 9 | tests/Bastion.Client.Tests/Fakes/FakeFriendDirectory.cs:11 | evento arriba de la propiedad en una clase nueva | 52 | la propiedad arriba del evento |
| 3 | src/Bastion.Client/Screens/MainMenu/History/RivalPickerViewModel.cs:27 | evento arriba de las propiedades en una clase nueva | 54 | el evento debajo de `IsOpen` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestRoomInvitationViewModel.cs:36 | propiedad estática `Failures` arriba del constructor | 77 | debajo del constructor |

### 7.2.2 · Las excepciones que salen se documentan y se declaran en el contrato (3)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 1 | src/Bastion.Contracts/Accounts/Login/IAccountService.cs:69-72 | CompleteLogIn puede enviar InvalidCredentialsFault y el contrato no la declara ni la documenta | 02 | [FaultContract(typeof(InvalidCredentialsFault))] y su <exception>, también en CompleteLogInWithEmailCode |
| 1 | src/Bastion.Server.Application/Sessions/ISessionExpiryService.cs:10-15 | falta documentar `ConcurrentChangeException`, que el método deja salir | 15 | etiqueta `<exception>` con esa excepción |
| 1 | src/Bastion.Server.Application/Registrations/IAccountRegistrationService.cs:63 | `ResendVerificationCode` no documenta `ConcurrentChangeException` | 21 | agregar el `<exception>` |

### 9.4.4 · Cómo leer un diccionario (3)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 5 | src/Bastion.Server.Host/Sessions/DeviceDirectory.cs:32, 53, 68, 81, 94 y 115 | `TryGetValue` dentro del `if` con un tipo de referencia | 14 | `GetValueOrDefault` en una variable anulable y `if (… is null)` |
| 5 | src/Bastion.Domain/Profiles/SocialNetworkCatalog.cs:171 | `TryGetValue` de un tipo de valor dentro del `if` | 46 | el resultado en una variable `bool` con nombre y luego el `if` |
| 5 | src/Bastion.Client/Screens/MainMenu/Profile/PlayerCardActionsViewModel.cs:350 | `TryGetValue` de un tipo de valor dentro del `if` | 51 | el resultado en una variable `bool` con nombre y luego el `if` |

### Acuerdo del equipo · Una condición que mezcla «y» con «o» (3)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 5 | src/Bastion.Client/Screens/MainMenu/Settings/ProfilePhotoViewModel.cs:70 | `CanRemove` devuelve una condición que mezcla «y» con «o» en la misma condición | 43 | guarda `if (HasPhoto) { return true; }` y la comparación que queda |
| 5 | src/Bastion.Client/Platform/JpegScanCounter.cs:39 | condición que mezcla `or` y `and` con paréntesis en el `return` | 45 | una guarda y la comparación que queda |
| 5 | src/Bastion.Domain/Matches/Moves/TurnPolicy.cs:14-15 | condición que mezcla «o» con «y» en el `return` | 83 | una guarda con `CanMovePawn` y la condición que queda |

### Acuerdo del equipo · Lo que solo usa su clase va en `private` (3)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 5 | src/Bastion.Client/Platform/ImageSize.cs:5-6 | constantes públicas que solo usa su propia clase (`MaximumSide` y `MaximumPixelCount`) | 44 | las dos en `private const` |
| 9 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/PrivateRoomSampleFactory.cs:10 | constante pública que solo usa su propia clase (`NewcomerNickname`) | 69 | `private const` |
| 9 | tests/Bastion.Server.Application.Tests/Matches/BlockedPawnMatchFactory.cs:18, 20, 38, 47 y 62 y tests/Bastion.Domain.Tests/Matches/BlockedPawnMatchFactory.cs:37 | miembros públicos que nadie usa fuera de la clase; tres no los usa nadie | 83 | `Play` y `StartedAt` en `private`; quitar `TwoWalls`, `LastWall` y `CreateBeforeLastWall` de la copia de Application |

### 2.1.6 · El campo de un control dice qué control es (2)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 9 | tests/Bastion.Client.Tests/Controls/TestSingleLineInput.cs:15 | el campo _input guarda un PasteProbe (un control) y su nombre no lo dice | 01 | _pasteProbe |
| 7 | src/Bastion.Client/Screens/MainMenu/Settings/PasswordChangeDialogView.cs:22 | campo `_confirmationField` que guarda un `PasswordField` | 29 | `_confirmationPasswordField` |

### 10.1.1 · La bitácora es un campo estático con el tipo de la clase (1)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 6 | src/Bastion.Server.Host/PeriodicReviewService.cs:13 y 21 | `ILog` de instancia con `GetLogger(GetType())` | 65 | `private static readonly ILog` con `typeof(…)` y el nombre de la revisión en el mensaje |

### 2.2.2 · Tres parámetros como máximo (1)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 11 | tests/Bastion.Client.Tests/Screens/MainMenu/Rooms/TestPrivateRoomTexts.cs:85-89 | prueba con cuatro parámetros | 77 | dos pruebas, o un `TheoryData<PrivateRoomOptions, bool, bool>` |

### 2.4.1 · Las clases van en singular (1)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 6 | src/Bastion.Server.Host/Sessions/PlayerDevices.cs:8 | clase que se instancia con nombre en plural | 14 | `PlayerDeviceGroup` |

### 9.4.2 · El nulo que solo lanza se escribe con `??` (acuerdo del equipo) (1)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 1 | src/Bastion.Domain/Accounts/Account.cs:119-127 | RequireEmail comprueba el nulo con un if que solo lanza | 05 | return Email ?? throw new InvalidOperationException(…); |

### 9.7.1 · En un `async void`, todo va dentro del `try` (1)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 1 | src/Bastion.Client/Screens/Registration/EmailVerificationView.cs:173; src/Bastion.Client/Screens/Registration/RegistrationView.cs:568 y 587 | guarda fuera del `try` en un `async void` | 20 | la guarda como primera instrucción del `try` |

### Acuerdo del equipo · Comprobar que un constructor lanza con `Func<T>` (1)

| Lote | Dónde | Qué pasa | Commit | Cómo quedaría |
|---|---|---|---|---|
| 9 | tests/Bastion.Client.Tests/Accounts/TestLoggedInSession.cs:20 | Action para comprobar que un constructor lanza | 03 | Func<LoggedInSession> create = () => new LoggedInSession(…); |

## Los últimos 13 commits

Son los del final de la partida y de la reconexión. Tienen 36 faltas: 24 en el código y 12 solo en las pruebas. Los números de renglón son los de la versión 3fd94050.

| Lote | Dónde | Qué pasa | Commit | Regla | Cómo quedaría |
|---|---|---|---|---|---|
| 3 | src/Bastion.Client/Screens/AnswerPause.cs:7 | la clase `AnswerPause` ya existe, pero `RivalPickerViewModel.cs:29`, `SearchChoiceSheetViewModel.cs:32` y `RoomInvitationViewModel.cs:21 y 218` siguen con su propia pausa de medio segundo | 86 | 4.4.1 y 4.4.2 | las tres ventanas usan `AnswerPause` y pierden su constante y su cuenta |
| 7 | src/Bastion.Client/Screens/Matches/Draws/DrawRequest.cs:3 | el `enum` `DrawRequest` nombra la llamada al servidor que se quedó sin respuesta, no un objeto del juego | 87 | 2.14.4 | `DrawAction`, con el campo `_unconfirmedAction` |
| 8 | src/Bastion.Client/Screens/Matches/Draws/MatchDrawViewModel.cs:293 | todo el cuerpo de `AskForEndAfterAccepting` va dentro de `if (isAccepted)` | 87 | 4.2.1 | guarda `if (!isAccepted) { return; }` |
| 8 | src/Bastion.Server.Application/Matches/ConfirmedMatchSave.cs:21 y 43, src/Bastion.Server.Application/Matches/Connection/MatchConnectionService.cs:220 y src/Bastion.Server.Application/Matches/Draws/MatchDrawService.cs:128 | parámetros con un delegado nombrados con verbo o pregunta: `save` e `isSaved` | 89 | 2.1.5 | `saveOperation` y `savedCheck` |
| 2 | src/Bastion.Server.Application/Matches/Abandonment/MatchAbandonmentService.cs:139 y src/Bastion.Server.Application/Matches/Closure/MatchCloser.cs:124 y 250 | la salida de un jugador se guarda y se confirma con los mismos renglones en dos clases | 89 | 4.4.1 | un método `SaveDeparture(Match match, int departingAccountId)` en `IMatchCloser` |
| 8 | src/Bastion.Server.Application/Matches/ConfirmedMatchSave.cs:48 | `return` con `GetValue()` dentro de la llamada a `isSaved` | 89 | Acuerdo sobre los `return` | guarda `if (!storedMatch.IsFound)`, `Match match = storedMatch.GetValue();` y `return savedCheck(match);` |
| 2 y 8 | src/Bastion.Server.Application/Matches/Abandonment/MatchAbandonmentService.cs:142; src/Bastion.Server.Application/Matches/Closure/MatchCloser.cs:63, 224 y 251; src/Bastion.Server.Application/Matches/Connection/MatchConnectionService.cs:191 y 278; src/Bastion.Server.Application/Matches/Draws/MatchDrawService.cs:66 y 94 | lambda pasada directo a un método propio | 89 | 5.1.1 | guardarla antes en una variable `Predicate<Match>` con nombre |
| 2 y 8 | src/Bastion.Server.Application/Matches/Abandonment/MatchAbandonmentService.cs:36, src/Bastion.Server.Application/Matches/Closure/MatchCloser.cs:39, src/Bastion.Server.Application/Matches/Connection/MatchConnectionService.cs:46, src/Bastion.Server.Application/Matches/Draws/MatchDrawService.cs:39 y src/Bastion.Server.Application/Matches/Moves/MatchMoveService.cs:46 | `ConfirmedMatchSave` trabaja con la base de datos y cinco servicios la crean con `new` | 89 | 10.1.1 y 10.2.1 | una interfaz `IConfirmedMatchSave` registrada en el servidor y recibida por el constructor |
| 8 | src/Bastion.Domain/Matches/Match.cs:213 | `bool hadTurn`: `had` no está entre los prefijos | 90 | 2.1.4 | `isTurnHolder` |
| 8 | src/Bastion.Domain/Matches/Match.cs:809 | todo el cuerpo de `StartTurnNoEarlierThan` va dentro de un `if` | 90 | 4.2.1 | guarda `if (startedAt <= TurnStartedAt) { return; }` |
| 8 | tests/Bastion.Server.Application.Tests/Matches/TestMatchReviewLog.cs:24 | parámetro `bool expectedHasFallenBehind`, que no empieza con un prefijo de la lista | 91 | 2.1.4 | `isGapExceeded` |
| 8 | src/Bastion.Server.Application/Matches/Closure/MatchCloser.cs:86 | `SettleOverdue` público sin revisar `match` | 91 | 9.4.1 | `ArgumentNullException.ThrowIfNull(match);` al inicio |
| 8 | src/Bastion.Server.Application/Matches/Clock/MatchClockService.cs:111 | `catch (MatchClosurePendingException)` que registra en Info y sin la excepción | 91 | 11.1.1 | `_logger.Warn(…, ex)`, como `TryExpireClock` en la misma clase |
| 10 | tests/Bastion.Client.Tests/Screens/Matches/TestMatchDrawViewModel.cs:888 | `PawnMovedEventArgs move`, una de las palabras que la regla no deja usar para un dato | 92 | 2.1.5 | `pawnMove` |
| 10 | tests/Bastion.Client.Tests/Screens/Matches/TestMatchAbandonmentViewModel.cs:849 | lambda con cuerpo de bloque y otra lambda dentro | 92 | 5.1.1 | un método `LeaveAgain()` asignado como grupo de método |
| 10 | tests/Bastion.Client.Tests/Screens/Matches/TestMatchAbandonmentViewModel.cs:754, 765, 776 y 849, TestMatchDrawViewModel.cs:596, 607 y 658 y TestMatchEndViewModel.cs:782 | lambdas que asignan una variable de fuera | 92 | 5.1.2 | un campo y un método que lo asigna |
| 9 | tests/Bastion.Client.Tests/Screens/Matches/TestMatchConnectionCatchUp.cs:495 | `WaitForQuestionsAsync`, método propio que termina en `Async` | 93 | 2.14.4 | `WaitForQuestions` |
| 9 | tests/Bastion.Client.Tests/Screens/Matches/TestMatchConnectionCatchUp.cs:36 | campo de cuatro renglones pegado al de arriba | 93 | 3.2.1 | un renglón en blanco antes |
| 8 | src/Bastion.Client/Screens/Matches/Connection/MatchConnectionViewModel.cs:467-475 y 694-701 | el mismo bloque y las mismas dos llamadas en `FinishReconnecting` y `ApplyRefreshedMatch` | 93 | 4.4.1 | un método que los dos llamen |
| 8 | src/Bastion.Client/Screens/Matches/Connection/MatchConnectionViewModel.cs:375 y src/Bastion.Server.Application/Matches/Connection/MatchConnectionService.cs:155 | resta con comparación en el `return`, y llamada con `with` | 93 | Acuerdo sobre los `return` | una variable con nombre antes del `return` |
| 5 | src/Bastion.Server.Host/Sessions/DeviceDirectory.cs:68 | `TryGetValue` con un tipo de referencia en `HasChosenOtherThan` | 93 | 9.4.4 | `GetValueOrDefault` y `if (playerDevices is null)` |
| — | tests/Bastion.Client.Tests/Screens/Matches/TestMatchConnectionCatchUp.cs:17 | clase de prueba con el nombre de un tema, no de la clase examinada (`MatchConnectionViewModel`) | 93 | 12.1.1 | según lo que decida el equipo |
| 9 | tests/Bastion.Client.Tests/Screens/Matches/TestMatchConnectionCatchUp.cs:443 | `FailAfterAsync`, método propio que termina en `Async` | 94 | 2.14.4 | `FailAfter` |
| 8 | src/Bastion.Client/Screens/Matches/Connection/MatchConnectionViewModel.cs:539 | `return` con `?:` | 94 | Acuerdo sobre los `return` | un `if` con retorno anticipado |
| 9 | tests/Bastion.Server.Host.Tests/Matches/TestMatchConnectionWatcher.cs:244 | `ReviewOnceAsync`, método propio que termina en `Async` | 95 | 2.14.4 | `ReviewOnce` |
| 8 | src/Bastion.Server.Host/Matches/MatchConnectionWatcher.cs:116 y 126 | todo el cuerpo dentro de un `if` en `KeepUnrecordedDisconnection` y `ForgetUnrecordedDisconnection` | 95 | 4.2.1 | el resultado en una variable `bool`, retorno anticipado y luego el registro |
| 8 | src/Bastion.Server.Application/Matches/MatchGate.cs:16 | `volatile bool _isClosed` en lugar de un campo `Lock` | 95 | 9.7.3 | un campo `Lock`, o un acuerdo del equipo que permita `volatile` para un solo `bool` |
| 8 | src/Bastion.Server.Host/Matches/MatchConnectionWatcher.cs:103 | `catch (MatchClosurePendingException)` que registra en Info y sin la excepción | 95 | 11.1.1 | `_logger.Warn(…, ex)` |
| 7 | src/Bastion.Client.Networking/Notifications/NotificationClient.cs:438 | todo el cuerpo de `ScheduleKeepAliveFor` dentro de un `if` | 96 | 4.2.1 | una guarda con `return` cuando no hay conexión o el canal ya no es `_sessionChannel`, dentro del mismo `lock` |
| 8 | src/Bastion.Client.Networking/Matches/Connection/FoundOngoingMatch.cs:13 | `HasMissedMatch` calcula su valor con `=>` fuera de un modelo de vista | 97 | 2.11.4 | un método `HasMissedMatch()` |
| 8 | src/Bastion.Client/Screens/MainMenu/MainMenuViewModel.cs:404-406 | `?:` cuyas dos ramas llaman a métodos que preguntan al servidor y abren la partida | 97 | 4.5.1 | un método con `if` y retorno anticipado |
| 10 | tests/Bastion.Client.Tests/Screens/MainMenu/TestMainMenuViewModel.cs:368, 379 y 1129 | lambdas suscritas que asignan una variable o un campo de fuera | 97 | 5.1.2 | `HandleMatchResumed`, que ya existe, y un campo con su método `HandleMatchMissed` |
| 8 y 9 | src/Bastion.Client/Screens/MainMenu/MainMenuViewModel.cs:421, src/Bastion.Server.Host/Matches/MatchService.cs:117, tests/Bastion.Client.Tests/Screens/Matches/TestMatchViewModel.cs:472 y tests/Bastion.Server.Application.Tests/Fakes/FakeMatchRepository.cs:266 | `return` con `?:` | 97 | Acuerdo sobre los `return` | un `if` con retorno anticipado |
| 8 | src/Bastion.Server.Adapters/Persistence/Repositories/MatchRepository.cs:397-398 | consulta de EF con dos condiciones unidas con `&&` en cada `.Where` | 97 | 5.1.1 | un `.Where` por condición |
| 9 | tests/Bastion.Client.Tests/Screens/Matches/TestMatchConnectionViewModel.cs:546 | `bool wasAway`, con un prefijo que no está en la lista | 98 | 2.1.4 | `isMarkedAway` |
| 9 | tests/Bastion.Server.Host.Tests/Matches/TestMatchConnectionWatcher.cs:221-222 | el argumento de `.Do(` partido en dos renglones sin terminar en el paréntesis | 98 | 3.5.1 | las excepciones en variables y `.Do(Callback.FirstThrow(…).ThenThrow(…));` en un renglón |

## Los 98 commits

| # | Commit |
|---|---|
| 01 | Let players sign in with only the keyboard |
| 02 | Check sanctions on every login and keep the nickname in the form |
| 03 | Limit the wrong codes per account and say when a suspension ends |
| 04 | Add the email code purpose and its access log results |
| 05 | Add the domain rules for the email code |
| 06 | Send and check the email code in the application |
| 07 | Offer the email code through the account and second factor services |
| 08 | Call the email code operations from the client |
| 09 | Let the login code screen use the email code |
| 10 | Turn the second factor off with an email code |
| 11 | Email the player when the second factor is turned off |
| 12 | Count the wrong passwords that arrive at the same time |
| 13 | Stop the notifications of a closed session |
| 14 | Keep the notifications of every device of a player |
| 15 | Close the sessions that reach their time limit |
| 16 | Bring the player back after a lost connection |
| 17 | Turn down outdated clients and clear up the login notices |
| 18 | Record the outdated clients in the access log |
| 19 | Close the gaps found in the final login review |
| 20 | Fill in the sign-up form with the keyboard and fix its notices |
| 21 | Keep the previous sign-up code when the new email is not sent |
| 22 | Turn down outdated games when they create an account |
| 23 | Recognize disguised banned words in nicknames |
| 24 | Cover the sign-up rules that had no test |
| 25 | Try the mail server once more before giving up on the code |
| 26 | Tell guests what their account can do and hide the elo they lack |
| 27 | Stop sending the lobby chat to guests and cover the guest rules |
| 28 | Give the room to a player with an account and allow more guests per hour |
| 29 | Fix the keyboard and the notices of the password change |
| 30 | Save the password change at once and check the password again |
| 31 | Tell the owner by email when the password changes |
| 32 | Record the password changes the server turns down |
| 33 | Cover the password change rules and find the match after a lost answer |
| 34 | Make the two-step dialog work with the keyboard and drop stale notices |
| 35 | Tell the real two-step status apart from an unknown one |
| 36 | Check the account again before a login or a two-step change is saved |
| 37 | Keep the earlier email code when another one cannot be sent |
| 38 | Show the time left to type the two-step code in Settings |
| 39 | Tell the owner by email when two-step verification is turned on |
| 40 | Say what each step of two-step verification does |
| 41 | Cover the two-step rules that no test was watching |
| 42 | Load the profile before it can be saved and edit it with the keyboard |
| 43 | Say what was saved when only the profile photo fails |
| 44 | Reject huge photos before opening them |
| 45 | Rebuild profile photos and check image files before opening them |
| 46 | Accept profile links the way players write them |
| 47 | Let the player retry saving the language |
| 48 | Let the last device win when two save the same profile |
| 49 | Test the profile rules that nothing checked |
| 50 | Clean the player card between players and keep its buttons in place |
| 51 | Keep the player card and the friend list in agreement |
| 52 | Turn off the challenge in the player card of a disconnected friend |
| 53 | Fit long names and links in the player card |
| 54 | Open the player card from the match history |
| 55 | Say what happened in the notices of the player card |
| 56 | Cover the untested rules of the player card |
| 57 | Reject a password change when the account was locked meanwhile |
| 58 | Close the sessions when wrong codes lock the account |
| 59 | Shorten two notices of the log-in code and the profile links |
| 60 | Let the match search answer to Enter and say what failed |
| 61 | Wait for the server before closing a cancelled search |
| 62 | Keep only the latest match search of each player |
| 63 | Agree with the server after the connection comes back |
| 64 | Keep the players in the queue until their match is saved |
| 65 | Keep the server running when a periodic review fails |
| 66 | Tell the player when a match search takes long |
| 67 | Cover the match search rules that had no tests |
| 68 | Let the room windows answer to Enter and wait for the server |
| 69 | Tell the players what happened with their room |
| 70 | Leave the room only once the server answers |
| 71 | Show the real room when an answer is lost |
| 72 | Keep out the players kicked after leaving |
| 73 | Start the match without holding the other rooms |
| 74 | Never keep a player in a room and in the queue |
| 75 | Keep the seat of a player who lost the connection |
| 76 | Close the rooms nobody uses |
| 77 | Cover the room rules that had no tests |
| 78 | Check the pending closing of the room before reading it |
| 79 | Keep the clicks and keys of a dialog away from the board |
| 80 | Ask the server when the board may be out of date |
| 81 | Check whether a move was saved when the database fails |
| 82 | Keep the newest status of a rival when coming back to a match |
| 83 | Skip the turn of a player who has nothing to play |
| 84 | Show what the last move changed on the board |
| 85 | Cover the remaining move rules with tests |
| 86 | Always show how a match ended and ignore stray clicks |
| 87 | Find out how a match ended when an answer is lost |
| 88 | Count the moves between draw offers as the server does |
| 89 | Check whether the end of a match was saved before retrying |
| 90 | Close what has already run out before applying an action |
| 91 | Do not charge players for the time the server could not work |
| 92 | Cover the rules of the end of a match that had no test |
| 93 | Return to the match in time and only on the chosen device |
| 94 | Tell the truth about a match while the connection is lost |
| 95 | Keep trying to record who left a match when the database fails |
| 96 | Notice a dead connection in less than a minute |
| 97 | Show how a match ended to the player who missed it |
| 98 | Cover the rules of the return to a match that had no test |
