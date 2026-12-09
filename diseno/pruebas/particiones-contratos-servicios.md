---
tipo: referencia
verificado: 2026-12-08 (contratos, servicios del Host y clientes de red leídos en el código de ese día; nada escrito en el repositorio; lo que no se verificó lo dice la sección 10)
---
# Particiones de equivalencia y valores límite para la comunicación cliente-servidor

Estado: análisis del 2026-12-08 sobre particiones y valores límite para la comunicación cliente-servidor; no tiene decisión propia. La técnica por capa que manda es [[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]], y la forma de cada lote, [[D-275j-cada-lote-de-pruebas-decide-que|D-275j]]. Esta es la copia compartida. La de trabajo está en `bastion2.0/context/revision-pruebas/particiones-contratos-servicios.md` y se vuelve a copiar aquí cada vez que cambia.


Fecha: 8 de diciembre de 2026. Alcance: los contratos (`Bastion.Contracts`), los servicios del servidor
(`Bastion.Server.Host`) y los clientes de red (`Bastion.Client.Networking`), es decir, todo lo que hace que una
petición del cliente llegue al servidor y que la respuesta o el error regresen. No se cambió nada del repositorio.

## 1. Respuesta corta

Sí conviene usar particiones de equivalencia con valores límite, pero el esquema «flujo normal, un alterno y todas
las excepciones» hay que aplicarlo con tres ajustes para que de verdad reduzca pruebas sin perder cobertura:

1. **El flujo normal y el alterno se prueban por operación del contrato, no por caso de uso.** Un caso de uso
   usa varias operaciones (CU-11 usa `JoinRoom`, `SetReady` y `LeaveRoom`), y cada operación tiene su propio
   camino de ida y vuelta.
2. **«Un alterno» debe ser «un alterno por cada tipo de falla» de la operación.** `JoinRoom` solo tiene una falla
   tipada (`RoomRejectedFault`), así que basta uno. `MovePawn` tiene tres (`MatchNotJoinedFault`,
   `NotYourTurnFault`, `IllegalMoveFault`) y cada una pasa por un bloque `catch` distinto en el servidor y en el
   cliente; con un solo alterno, dos de esos bloques quedan sin probar.
3. **Las excepciones de los casos de uso se prueban donde están programadas, no una vez por caso de uso.** De las
   123 excepciones escritas en los 27 casos de uso, la gran mayoría se reduce a seis clases (tiempo agotado,
   conexión rota, servidor inalcanzable, falla interna del servidor, mensaje mal formado y sesión inválida), y el
   código que las atiende existe una vez por servicio en el servidor y una vez por cliente. «Se agota el tiempo de
   espera» aparece en 26 casos de uso, pero en el código son los mismos 16 bloques `catch (TimeoutException)`, uno
   por cliente: 16 pruebas lo cubren todo.

Además, los **motivos de rechazo** (por ejemplo, `RoomFull`, `Kicked`, `TooManyAttempts`) no son una sola clase de
equivalencia: cada valor se traduce con su propia entrada en un diccionario, así que un error en una sola entrada
pasa desapercibido si solo se prueba otro valor. Hay 94 valores en 17 enumeraciones. La forma barata de cubrirlos
todos es **una prueba por enumeración que recorre todos sus valores**, no una prueba por valor ni una por caso de
uso.

Con estos ajustes, la estimación es de **unos 420 casos de prueba** (unos 390 métodos, porque algunos son
`[Theory]` con varias filas) para cubrir todos los caminos de comunicación. Sin particiones, probando cada
operación contra cada clase de entrada y de salida, serían **unos 1 330**: la propuesta los reduce en un 68 %. Hoy
hay 107 métodos (144 casos) en esta zona, que solo prueban 6 de los 16 clientes y nada del servidor. La sección 6.1
detalla la reducción y la cobertura que se espera.

## 2. Las piezas que intervienen

Una llamada pasa por estas piezas, y cada una puede fallar de una forma distinta:

```
ViewModel ─► RoomClient ─► IServiceChannel ─► [ net.tcp: serialización y TLS ] ─► RoomService ─► IPrivateRoomService
   (cliente)  traduce el modelo                                                      valida, traduce   (aplicación)
              a DTO y la falla                                                       el resultado y
              a excepción                                                            la excepción a falla
```

| Pieza | Qué contiene | Pruebas hoy |
|---|---|---|
| Contratos | 17 contratos con 66 operaciones (7 de un solo sentido y el callback de notificaciones); 138 archivos con `[DataContract]` y 317 `[DataMember]`; 24 tipos de notificación registrados con `[KnownType]`; 17 enumeraciones de motivos con 94 valores | ninguna |
| Servidor (`Host`) | 16 servicios con unas 117 ramas `catch`; traductores de resultados y de fallas (`RoomTranslator` tiene 312 líneas) | ninguna; 0 % de cobertura |
| Cliente de red | 16 clientes, sus traductores y `ServiceFailureTranslator` | 107 métodos; 6 clientes probados y 10 sin ninguna prueba; en la muestra de mutantes solo se detectó el 30 % |

## 3. Cómo se lee un caso de uso para esta capa

Cada parte del caso de uso se clasifica antes de escribir pruebas:

| Parte del caso | Qué es para la comunicación | Dónde se prueba |
|---|---|---|
| Flujo normal | una o varias operaciones que responden bien | una prueba de ida y vuelta por operación |
| Flujo alterno que nace de un rechazo del servidor | una falla tipada con un motivo | una prueba por tipo de falla de la operación; los motivos, en la prueba de su enumeración |
| Flujo alterno que solo pasa en el cliente (formato inválido, deseleccionar) | no viaja por la red | pruebas del modelo de vista, fuera de este análisis |
| Flujo alterno que llega como notificación (el anfitrión cambia los ajustes) | un mensaje del servidor por el callback | pruebas de notificaciones (sección 7.5) |
| Excepción de red o de base de datos | una de las seis clases de la sección 4.3 | una vez por servicio y una vez por cliente |
| Regla de negocio (RN) | ya vive en el dominio o en la aplicación | no se repite aquí |

### Ejemplo: CU-11, unirse a una sala con código

| Parte | Clase | Prueba de comunicación |
|---|---|---|
| Flujo normal | `JoinRoom` y `SetReady` responden con la sala | `JoinRoom_OpenRoom_ReturnsTheRoom`, `SetReady_Ready_ReturnsTheRoom` |
| FA-01 formato inválido | solo cliente | ninguna aquí |
| FA-02 no existe la sala | rechazo `RoomNotFound` | el alterno de `JoinRoom` (cualquiera de FA-02, 03, 04, 06, 09, 10 sirve, porque todos pasan por el mismo `catch`) |
| FA-03, 04, 06, 09, 10 | rechazos `MatchStarted`, `RoomFull`, `UnfinishedMatch`, `SearchingMatch`, `InRoom`, `TooManyAttempts`, `Kicked` | la prueba de la enumeración `RoomRejectionReason`, que cubre los 16 valores |
| FA-09 (segundos de espera) | dato extra de la falla | valor límite del redondeo (sección 5.1) |
| FA-05 quitar la marca de listo | `SetReady(false)` | otra entrada de la misma partición que el flujo normal de `SetReady`; no hace falta una prueba aparte |
| FA-07, FA-08 | notificaciones de sala actualizada o cerrada | pruebas de notificaciones |
| EX-01 falla de base de datos | falla interna | las ramas `catch` de `RoomService`, una vez para todo el servicio |
| EX-02 tiempo agotado, EX-03 conexión rota | transporte | las dos ramas de `RoomClient`, una vez para todo el cliente |
| EX-04 mensaje mal formado | entrada inválida | las guardas del servidor (sección 4.1) y el motivo desconocido en el cliente |

Para CU-11, el caso de uso tiene 10 alternos y 4 excepciones, pero solo hacen falta 3 pruebas propias (dos flujos
normales y un alterno); lo demás lo cubren pruebas que se comparten con CU-10 y CU-12.

## 4. Particiones de equivalencia

Una partición de equivalencia es un grupo de valores de entrada o de salida que el programa trata igual, así que
probar uno de ellos equivale a probarlos todos. Se combinan con el criterio de **cada clase al menos una vez**, no
con todas las combinaciones posibles; eso es lo que mantiene bajo el número de pruebas.

### 4.1 Entradas

| Entrada | Clases | Qué pasa hoy en el servidor |
|---|---|---|
| Token de sesión | nulo; desconocido o vencido; válido | nulo: `SessionTranslator.RequireSessionToken` lanza la falla de sesión antes de llegar a la aplicación. Desconocido: la aplicación lanza `InvalidSessionException` y el `catch` la traduce. Las dos terminan en `InvalidSessionException` en el cliente, pero son dos caminos distintos en el servidor |
| DTO de la petición | nulo; con una enumeración fuera de rango; válido | `RoomService.RequireSettings`, `MatchmakingService`, `RoomInvitationService` y `MatchService.PlaceWall` revisan `Enum.IsDefined`; otros revisan solo el nulo. Hay 24 guardas en los servicios y unas 9 más en los traductores |
| Texto opcional | nulo; vacío; con contenido | en `JoinRoom` y `KickPlayer` el nulo se convierte en vacío, así que nulo y vacío son una sola clase. En `FriendshipService` y `ConversationService` el código de amigo nulo es una falla |
| Número de página | negativo; válido | `MatchHistoryTranslator.RequireSelection` rechaza la página menor que cero |

El cliente nunca manda un token o un DTO nulo, porque cada método empieza con `ArgumentNullException.ThrowIfNull`.
Por eso las guardas del servidor se prueban llamando al servicio directamente, sin pasar por el cliente.

### 4.2 Salidas

| Salida | Clases |
|---|---|
| Éxito | la respuesta traducida al modelo del cliente |
| Rechazo | una clase por **tipo** de falla tipada de la operación; cada **motivo** se cubre en la prueba de su enumeración |
| Sesión inválida | `InvalidSessionException` en el cliente |
| Invitado sin permiso | `GuestAccountException` en el servidor, que sale como el motivo `GuestAccount` de la falla del servicio |
| Falla interna del servidor | cada tipo de excepción que el servicio atrapa (`DbException`, `DbUpdateException`, las de repositorio, `CryptographicException`, sin código de sala libre…) termina en `ServerErrorException` en el cliente |
| Transporte | tiempo agotado y conexión rota (`ConnectionLostException`), servidor inalcanzable (`ServerUnreachableException`) |

### 4.3 Las excepciones de los casos de uso, agrupadas

| Excepción en los casos de uso | Veces | Clase | Código que la atiende |
|---|---|---|---|
| Se agota el tiempo de espera de la respuesta | 26 | tiempo agotado | `catch (TimeoutException)` de cada cliente |
| La conexión se interrumpe (en sus variantes) | 16 | conexión rota | `catch (CommunicationException)` de cada cliente |
| No se puede establecer la conexión con el servidor | 3 | servidor inalcanzable | `ServiceFailureTranslator` (`EndpointNotFoundException`) |
| Fallo al escribir, consultar o confirmar en la base de datos | 31 | falla interna | las ramas `catch` de infraestructura de cada servicio |
| El mensaje recibido está malformado | 16 | entrada inválida | guardas del servidor; motivo desconocido en el cliente (lanza `ArgumentOutOfRangeException`) |
| La versión del protocolo es incompatible | 3 | conexión rota | solo se ve con un canal real (sección 7.6) |
| El servicio externo o el correo no está disponible | 5 | falla interna o rechazo | según cómo lo traduzca la aplicación |

Como `EndpointNotFoundException` y `FaultException` heredan de `CommunicationException`, cada cliente tiene en la
práctica solo dos ramas de transporte: la de `CommunicationException` y la de `TimeoutException`. Las cuatro
salidas de `ServiceFailureTranslator` ya tienen prueba; le faltan dos entradas: una `CommunicationException` sola
(hoy la conexión perdida solo se prueba con `TimeoutException`) y un tipo que no soporta.

## 5. Valores límite

El análisis de valores límite prueba el valor justo en el borde de una partición y el más cercano del otro lado,
porque ahí se cometen los errores de `<` contra `<=`. En esta capa los bordes son pocos; los límites del juego (200
caracteres de chat, 100 amigos, 320 KB de foto) ya los prueba el dominio y no se repiten.

### 5.1 Redondeo de segundos de espera

`RoomTranslator.ToFault` redondea hacia arriba (`Math.Ceiling`) los segundos que el jugador debe esperar
(CU-11 FA-09). `CountRemainingSeconds` también redondea hacia arriba y no baja de cero.

| Entrada | Esperado | Por qué |
|---|---|---|
| 0 ms | 0 | sin espera |
| 1 ms | 1 | lo mínimo por encima de cero redondea a un segundo completo |
| 1000 ms | 1 | segundo exacto, no sube |
| 1001 ms | 2 | apenas pasa del segundo |
| invitación vencida hace 1 s | 0 | no muestra números negativos |

Son dos pruebas `[Theory]`, con cuatro y tres filas.

### 5.2 Enumeraciones

El borde de una enumeración es el último valor definido y el primero que no lo está. En el servidor, el modo de
juego o la orientación del muro fuera de rango debe producir la falla de opciones inválidas. En el cliente, un
motivo que no conoce debe producir `ArgumentOutOfRangeException`, y no un rechazo equivocado.

### 5.3 Página

En el historial, la página −1 es falla y la 0 es válida. El límite superior (última página y la siguiente) lo
resuelve `RankingPaging` en la aplicación y se prueba allá.

### 5.4 Tamaño de los mensajes

Ni el enlace normal del servidor (`SecureNetTcp`) ni el del cliente (`ChannelLifecycle.CreateBinding`) fijan
`MaxReceivedMessageSize`, así que aceptan el valor por omisión de WCF: 65 536 bytes. Solo el enlace de fotos sube
a 512 KB. Las respuestas más grandes que viajan por el enlace normal
son la sala de chat (hasta 50 mensajes de 200 caracteres), la lista de amigos (hasta 100) y las conversaciones.
Si el peor caso pasa de 64 KB, el jugador vería «conexión perdida» y no un error claro. No lo medí. Se puede
probar sin red: se arma la respuesta más grande válida, se serializa con `DataContractSerializer` y un escritor
binario, y se revisa que mida menos de 65 536 bytes. Son unas cuatro pruebas.

La foto no necesita esta prueba: el cliente ya rechaza una foto de más de 320 KB en `ProfilePhotoPreparer`, antes
de enviarla, y el límite del enlace es de 512 KB.

### 5.5 Revisiones del cliente sobre la respuesta y el certificado

La muestra de mutantes encontró dos bordes del cliente que hoy ninguna prueba toca:

- `LeaderboardContractTranslator` acepta un ranking con `QualifiedPlayerCount >= 0`. Falta el caso de 0 jugadores
  clasificados, que es válido; si alguien cambia `>=` por `>`, hoy no falla ninguna prueba.
- `ThumbprintX509CertificateValidator` decide si hay huella configurada con `Length > 0`. Falta el caso de la huella
  vacía.

Son dos casos más.

## 6. Cuántas pruebas hacen falta

Por contrato, contando un flujo normal por operación, un alterno por tipo de falla, la sesión y el invitado una
vez por servicio, cada rama de infraestructura una vez, cada guarda, cada operación de un solo sentido y las dos
ramas de transporte de cada cliente:

| Contrato | Operaciones | Normal | Alternos | Sesión e invitado | Infraestructura | Guardas | Un sentido | Transporte | Total |
|---|---|---|---|---|---|---|---|---|---|
| `IAccountService` | 4 | 3 | 8 | 0 | 6 | 6 | 1 | 2 | 26 |
| `IAccountSettingsService` | 2 | 2 | 2 | 1 | 4 | 0 | 0 | 2 | 11 |
| `ITwoFactorService` | 7 | 5 | 11 | 2 | 5 | 1 | 2 | 2 | 28 |
| `IChatService` | 3 | 3 | 5 | 2 | 2 | 0 | 0 | 2 | 14 |
| `IFriendshipService` | 8 | 8 | 8 | 2 | 2 | 1 | 0 | 2 | 23 |
| `ILeaderboardService` | 2 | 2 | 2 | 2 | 2 | 2 | 0 | 2 | 12 |
| `IMatchService` | 8 | 8 | 13 | 1 | 3 | 3 | 0 | 2 | 30 |
| `IMatchHistoryService` | 1 | 1 | 1 | 2 | 1 | 0 | 0 | 2 | 7 |
| `IMatchmakingService` | 3 | 1 | 1 | 2 | 3 | 3 | 2 | 2 | 14 |
| `IConversationService` | 4 | 4 | 7 | 2 | 2 | 1 | 0 | 2 | 18 |
| `IProfileService` | 6 | 6 | 6 | 2 | 3 | 0 | 0 | 2 | 19 |
| `IRegistrationService` | 3 | 3 | 4 | 0 | 4 | 3 | 0 | 2 | 16 |
| `IReportService` | 1 | 1 | 1 | 2 | 6 | 0 | 0 | 2 | 12 |
| `IRoomInvitationService` | 3 | 3 | 5 | 2 | 4 | 1 | 0 | 2 | 17 |
| `IRoomService` | 8 | 7 | 6 | 2 | 6 | 3 | 1 | 2 | 27 |
| `ISessionService` | 2 | 1 | 0 | 1 | 1 | 0 | 1 | 2 | 6 |
| **Total** | **65** | **58** | **80** | **25** | **54** | **24** | **7** | **32** | **280** |

A eso se agrega:

| Grupo | Métodos | Casos |
|---|---|---|
| Pruebas por contrato (tabla anterior) | 280 | 280 |
| Guardas que viven en los traductores (`ProfileTranslator`, `MatchHistoryTranslator`, `ReportTranslator` y otros) | 9 | 9 |
| Segunda rama de sesión en las operaciones de un solo sentido (cuatro servicios la tienen aparte) y segunda rama de invitado en `TwoFactorService` | 5 | 5 |
| Motivos de rechazo: 17 enumeraciones × (servidor, cliente, motivo desconocido) | 51 | 51 |
| Convenciones de los contratos: `[DataMember]`, `[EnumMember]`, `[KnownType]` y la ida y vuelta de cada falla | 4 | 30 |
| Notificaciones: 24 tipos en el cliente y el registro de canales en el servidor | 30 | 30 |
| Valores límite: redondeo, página, tamaño de mensajes y las dos revisiones del cliente | 10 | 15 |
| **Total** | **389** | **420** |

Comparación con otras formas de hacerlo:

| Esquema | Pruebas | Qué deja fuera o repite |
|---|---|---|
| Literal por caso de uso: normal + un alterno + todas las excepciones | unas 177 | repite 26 veces el tiempo agotado; deja sin probar 22 tipos de falla, unos 80 de los 94 motivos, las ramas `catch` que ningún caso nombra (`CryptographicException`, sin código de amigo libre) y la serialización |
| Por caso de uso con todos los alternos y excepciones | unas 370 | un tercio de los alternos son del cliente, no de la red; sigue repitiendo las excepciones y sin probar la serialización |
| Cada operación contra cada clase, sin particiones | unas 1 330 | nada, pero la mayoría son pruebas que ejercen el mismo código |
| **Propuesto** (secciones 4 a 6) | **unas 420** | solo lo que necesita un canal real: TLS, la serialización por `net.tcp` y el canal dúplex (sección 7.6) |

El propuesto tiene un número parecido al de hacer todos los alternos por caso de uso, pero con él se ejecuta cada
rama `catch`, cada guarda y cada entrada de los diccionarios de traducción, mientras que la versión por caso de uso
deja más de la mitad sin tocar.

### 6.1 Reducción y cobertura esperada

**De dónde sale la reducción.** Se compara con probar cada operación contra cada clase de entrada y de salida, sin
agrupar (todos los números son casos, es decir, lo que xUnit ejecuta):

| Grupo | Sin particiones | Propuesta | Por qué baja |
|---|---|---|---|
| Flujos normales | 65 | 65 | uno por operación en los dos esquemas |
| Motivos y alternos | 481 | 131 | cada motivo se prueba una vez por enumeración (51) y cada operación solo con un alterno por tipo de falla (80), en lugar de cada motivo en cada operación más su motivo desconocido |
| Fallas internas del servidor | 233 | 54 | todas las operaciones de un servicio pasan por el mismo `Translate…Failures`, así que cada rama se prueba una vez |
| Transporte | 174 | 32 | todas las operaciones de un cliente pasan por el mismo `Call`: dos ramas por cliente en lugar de tres clases por operación |
| Sesión e invitado | 159 | 30 | igual que las fallas internas: una vez por servicio |
| Serialización | 138 | 30 | tres revisiones por reflexión cubren los 138 tipos, más una fila por tipo de falla |
| Guardas, notificaciones y valores límite | 78 | 78 | ya son una prueba por clase |
| **Total** | **1 328** | **420** | **908 casos menos (68 %)** |

Frente a lo que hay hoy, la propuesta no reduce: aumenta, porque hoy no hay pruebas del servidor. De los 144 casos
actuales, las 30 pruebas de cliente con servicio falso y la mayoría de las de traductores quedan repetidas por las de
ida y vuelta y se pueden quitar. Se quedan las 4 del validador de certificados y las 4 de
`ServiceFailureTranslator`, a las que se suman 2 que le faltan (sección 4.3). La capa terminaría con unos 430 casos.

**Cobertura por caminos.** Es la medida que se puede contar exacta en el código, y la propuesta cubre todos:

| Qué se cubre | Total en el código | Con la propuesta |
|---|---|---|
| Operaciones con su flujo normal | 65 | 65 |
| Pares operación y tipo de falla | 80 | 80 |
| Ramas `catch` de los 16 servicios del servidor | 117 | 117 |
| Guardas de entrada del servidor | 33 | 33 |
| Valores de motivo, en los dos sentidos | 94 | 94 |
| Tipos de notificación | 24 | 24 |
| Ramas de transporte de los clientes | 32 | 32 |
| Tipos del contrato revisados por reflexión | 138 | 138 |

**Cobertura por líneas.** El número de líneas de cada proyecto lo da la herramienta de cobertura; para el servidor
y `Bastion.Server.Adapters`, que no tienen pruebas, lo medí con una prueba vacía en una copia del repositorio. La
columna «hoy» es la medición del diagnóstico, cada proyecto con sus propias pruebas. La columna «con la propuesta»
es una estimación línea por línea: se toma como cubierta toda línea de las piezas que la propuesta ejercita, salvo
las que se explican abajo.

| Proyecto | Líneas | Hoy | Con la propuesta | Cambio |
|---|---|---|---|---|
| `Bastion.Domain` | 2 631 | 90.8 % | 90.8 % | sin cambio |
| `Bastion.Server.Application` | 5 027 | 95.8 % | 95.8 % | sin cambio |
| `Bastion.Server.Adapters` | 2 015 | 0 % | 0 % | sin cambio (no entra en la propuesta) |
| `Bastion.Server.Host` | 4 305 | 0 % | 86.4 % | +86.4 puntos (3 718 líneas) |
| `Bastion.Contracts` | 13 | 0 % | 0 % | sin cambio (ver abajo) |
| `Bastion.Client.Networking` | 3 552 | 48.9 % | 90.9 % | +42.0 puntos (1 491 líneas) |
| `Bastion.Client` | 20 988 | 37.5 % | 37.5 % | sin cambio |
| **Solución completa** | **38 531** | **43.6 %** | **57.2 %** | **+13.6 puntos (5 209 líneas)** |

Lo que queda sin cubrir en las dos capas de la propuesta:

| Motivo | Servidor | Cliente de red |
|---|---|---|
| Piezas que solo corren con un canal real o en segundo plano: arranque, certificado, registro de servicios, los seis servicios en segundo plano, `FriendPresenceReporter`, la suscripción de `SessionService`, la dirección del llamador; en el cliente, la conexión, los canales y la parte de `NotificationClient` que abre y cierra el canal | 519 | 289 |
| Ramas `default` que lanzan `ArgumentOutOfRangeException` con un valor que la otra capa nunca manda | 34 | 20 |
| Brazos de `switch` de enumeraciones que no son motivos (modo de juego, motivo de cierre, presencia…): el flujo normal solo pasa por uno | 18 | 19 |
| Partes opcionales de una respuesta (una oferta de tablas pendiente, un rival desconectado…): el flujo normal solo trae una forma | 16 | 6 |

Las dos últimas filas se pueden cubrir agregando particiones de salida: una prueba por cada traducción de
enumeración que no es motivo (23) y un caso por cada parte opcional de una respuesta (42). Son unos 65 casos más
para subir menos de un punto (servidor 87.2 %, cliente de red 91.6 %). En líneas casi no se nota, pero cada brazo
de un `switch` es una traducción que puede estar mal, así que conviene hacerlas después del resto.

`Bastion.Contracts` se queda en 0 % porque la herramienta solo cuenta 13 líneas, las de `EndpointCatalog`, que usa
la conexión real. Los 138 tipos del contrato son declaraciones que la herramienta no cuenta; para ellos la medida
útil son las revisiones por reflexión de la sección 7.3.

El total de la solución sube poco en proporción porque `Bastion.Client` (casi 21 000 líneas, la mayoría vistas de
Gum) y `Bastion.Server.Adapters` no entran en esta propuesta.

**Mutantes.** En la muestra del diagnóstico, de 30 mutantes de `Bastion.Client.Networking` las pruebas actuales
detectaron 9 (30 %). Con la propuesta se detectarían 15 o 16:

- 6 más que hoy sobreviven: el despachador de `MatchTakenOverNotification`, las dos llamadas de `RemovePhoto`, la
  comparación de `ProfileContractTranslator`, el borde de 0 jugadores del ranking y el de la huella vacía.
- Quizá 1 más: la llamada a `OnDisconnected` en `NotificationClient`, si las pruebas de notificaciones incluyen la
  desconexión.
- 4 no los detecta ninguna prueba posible: cambian el `return true` de un método auxiliar cuyo resultado nadie lee.
- 10 están en las piezas que solo corren con un canal real (conexión, canales y dirección del servidor).

Sin contar los 4 imposibles y los 10 fuera de alcance, quedan 17 mutantes; la propuesta detectaría 15 o 16 (entre
88 y 94 %), contra 9 de 17 (53 %) hoy. La muestra no tiene mutantes del servidor, porque hoy no hay pruebas que
puedan detectarlos.

## 7. Cómo armar las pruebas para que sean pocas y cubran mucho

### 7.1 Pruebas de ida y vuelta en memoria (la base)

Hoy las pruebas de cliente usan `FakeServiceChannel<T>` con un servicio falso, así que solo prueban la mitad del
cliente. La propuesta es poner el **servicio real del servidor** detrás de ese canal falso, con dobles de los
servicios de la aplicación:

```
RoomClient (real) ─► FakeServiceChannel<IRoomService> ─► RoomService (real) ─► FakePrivateRoomService (doble)
```

Una sola prueba recorre el traductor del cliente, la guarda del servidor, el traductor del servidor, la falla y su
conversión de vuelta. Así cada clase de equivalencia se prueba una vez para los dos lados, y no una vez en el
cliente y otra en el servidor. Esto es lo que más reduce el número de pruebas.

Lo que hace falta:

- Un proyecto nuevo, por ejemplo `tests/Bastion.Communication.Tests`, que referencie `Bastion.Client.Networking`,
  `Bastion.Server.Host` y `Bastion.Server.Application`. Todas las clases del servidor son `public`, así que no
  hace falta `InternalsVisibleTo`.
- Un doble por cada interfaz de aplicación que usan los servicios (unas 35, como `IPrivateRoomService`), con una
  propiedad para el resultado y otra para la excepción que debe lanzar, igual que `FakeReportService` en las
  pruebas actuales.
- Una fábrica de alcances de prueba que arme un `ServiceCollection` con esos dobles, para pasarla al constructor
  del servicio junto con `TimeProvider.System`.
- Una clase `FakeDbException : DbException`, porque `DbException` es abstracta.
- Alias `using`, porque el servidor y el cliente tienen tipos con el mismo nombre (`RoomRejectedException`,
  `RoomRejection`, `InvalidSessionException`) en espacios de nombres distintos.

Ejemplo de un alterno, en el estilo de las pruebas actuales (los nombres de los dobles son una propuesta):

```csharp
using ServerRoomRejectedException = Bastion.Server.Application.Rooms.RoomRejectedException;
using ServerRoomRejection = Bastion.Server.Application.Rooms.RoomRejection;

public sealed class TestRoomClient
{
    private const string SessionToken = "session-token";
    private const string RoomCode = "ABC123";

    private readonly FakePrivateRoomService _privateRoomService = new();
    private readonly RoomClient _roomClient;

    public TestRoomClient()
    {
        var roomService = new RoomService(FakeScopeFactory.With(_privateRoomService), TimeProvider.System);
        var channel = new FakeServiceChannel<IRoomService>(roomService);
        _roomClient = new RoomClient(channel, new FakeNotificationClient());
    }

    [Fact]
    public void JoinRoom_RoomFull_ThrowsRoomFull()
    {
        _privateRoomService.Failure = new ServerRoomRejectedException(ServerRoomRejection.RoomFull);
        Action joinRoom = () => _roomClient.JoinRoom(SessionToken, RoomCode);

        Exception? exception = Record.Exception(joinRoom);

        Assert.Equal(RoomRejection.RoomFull, (exception as RoomRejectedException)?.Rejection);
    }

    [Fact]
    public void JoinRoom_DatabaseFailure_ThrowsServerError()
    {
        _privateRoomService.Failure = new FakeDbException();
        Action joinRoom = () => _roomClient.JoinRoom(SessionToken, RoomCode);

        Exception? exception = Record.Exception(joinRoom);

        Assert.IsType<ServerErrorException>(exception);
    }
}
```

Lo que este tipo de prueba **no** cubre: la serialización real, porque el canal falso pasa los objetos sin
convertirlos a bytes. Eso lo cubren las pruebas de la sección 7.3.

### 7.2 Pruebas del servidor solo (guardas y un solo sentido)

Las guardas se prueban llamando a `RoomService` directamente, porque el cliente nunca manda nulos. Las operaciones
de un solo sentido (`LeaveRoom`, `CancelSearch`, `AbandonLogIn`…) no devuelven nada y se tragan los errores; la
prueba revisa que no salga ninguna excepción y que el doble de la aplicación se haya llamado (o no, con token
nulo). Revisar el mensaje de la bitácora es posible con un `MemoryAppender` de log4net, pero sería otra aserción;
conviene dejarlo para después.

### 7.3 Pruebas de los contratos sin red

Son pocas y atrapan errores que hoy nadie atraparía antes de jugar:

- **Cada propiedad pública de un `[DataContract]` tiene `[DataMember]`.** Si falta, el dato llega vacío al otro
  lado sin ningún error.
- **Cada valor de una enumeración del contrato tiene `[EnumMember]`.** Si falta, la serialización falla y el
  cliente ve «conexión perdida».
- **Cada clase que hereda de `Notification` aparece en un `[KnownType]`.** Si falta, el callback falla y el
  cliente se desconecta.
- **Cada falla tipada sobrevive a una ida y vuelta por `DataContractSerializer`** con sus datos (motivo, segundos,
  turno). Un `[Theory]` con una fila por tipo de falla.

Las tres primeras recorren el ensamblado con reflexión, así que cubren también los tipos que se agreguen después.

### 7.4 Mapeos de motivos: una prueba que recorre todos los valores

Los traductores de motivos son diccionarios (`RoomContractTranslator` tiene una entrada por cada uno de los 16
motivos de sala). Cuando el nombre del motivo es igual en los dos lados, una sola prueba compara todos:

```csharp
[Fact]
public void ToRejection_EveryReason_KeepsItsName()
{
    RoomRejectionReason[] reasons = Enum.GetValues<RoomRejectionReason>();

    IEnumerable<string> rejectionNames = reasons.Select(reason => RoomContractTranslator.ToRejection(reason).ToString());

    Assert.Equal(reasons.Select(reason => reason.ToString()), rejectionNames);
}
```

Tiene una sola aserción (regla 12.3.2) y, si alguien agrega un motivo al contrato y olvida el diccionario, falla.
Donde los nombres no coinciden (en el servidor, `RoomRejection.InvalidSettings` sale como
`RoomRejectionReason.InvalidOptions`) se usa un `[Theory]` con los pares escritos a mano. Las pruebas actuales de
traductores (69 métodos) se pueden reemplazar en buena parte por estas.

### 7.5 Notificaciones

`NotificationClient` reparte 24 tipos de notificación a sus eventos. Una prueba por tipo revisa que llegue el
evento correcto con los datos traducidos; las ramas de error del canal (`CommunicationException`,
`TimeoutException`, `ObjectDisposedException`) en `NotificationChannelRegistry` se prueban una vez cada una.
`SessionService.Subscribe` y `CallerAddress` dependen de `OperationContext`, que solo existe dentro de una llamada
real; esas partes quedan para la sección 7.6.

### 7.6 Opcional: una prueba con canal real por contrato

Levantar CoreWCF en la misma prueba, con un certificado de prueba, y llamar una operación por contrato. Cubriría
la serialización real, TLS, los límites de tamaño y la versión incompatible del protocolo, pero es lenta y
necesita el certificado. Conviene después de que lo demás esté hecho.

## 8. Cómo encaja con el estándar y con lo que ya existe

- Nombres: `Test` + la clase examinada (12.1.1) y `Método_Estado_Esperado` (12.2.1). Para la ida y vuelta, la
  clase examinada es el cliente (`TestRoomClient`); para las guardas, el servicio (`TestRoomService`).
- Una aserción por prueba (12.3.2): las pruebas por enumeración comparan secuencias con un solo `Assert.Equal`.
- `[Theory]` reduce métodos, no casos: xUnit corre una vez cada fila. En las tablas de este documento cuento
  pruebas, que es lo que importa para la cobertura.
- Las pruebas actuales de cliente con servicio falso (30 métodos) quedan cubiertas por las de ida y vuelta; se
  pueden quitar cuando las nuevas estén pasando.

## 9. Orden sugerido

1. Las cuatro pruebas de convenciones de los contratos (sección 7.3): son las más baratas y cubren los 138 tipos.
2. Las pruebas por enumeración de motivos (sección 7.4).
3. El proyecto de ida y vuelta con sus dobles, empezando por `IRoomService` (CU-10, CU-11 y CU-12), que ya tiene
   todos los tipos de prueba: normal, alterno, guardas, un solo sentido, infraestructura y valores límite.
4. Los demás servicios, en el orden de prioridad de los casos de uso: cuentas (CU-01 a CU-06), partida (CU-13 a
   CU-19), amigos y chat, y al final historial, ranking y reportes.
5. Notificaciones.
6. Si da tiempo, el canal real.

## 10. Lo que no verifiqué

- Los 420 casos son una estimación a partir del código (operaciones, fallas, ramas `catch` y guardas), no un
  conteo de pruebas escritas.
- La cobertura por caminos se contó en el código. En la cobertura por líneas, el tamaño de cada proyecto y la
  columna «hoy» están medidos; la columna «con la propuesta» es una estimación con reglas sobre el código (qué
  piezas ejercita cada grupo de pruebas), así que puede variar unos puntos. Se medirá de verdad cuando existan las
  pruebas.
- Los mutantes que «se detectarían» los juzgué leyendo cada uno contra la propuesta; no corrí pruebas nuevas.
- No medí el tamaño de las respuestas más grandes (sección 5.4).
- No revisé qué motivos exactos puede producir cada operación; la propuesta no lo necesita, porque los motivos se
  prueban por enumeración y no por operación.
- No compilé ningún ejemplo: los nombres de los dobles (`FakePrivateRoomService`, `FakeScopeFactory`,
  `FakeDbException`) son una propuesta.

## Fuentes de la técnica

- ISTQB (2023). *Certified Tester Foundation Level Syllabus v4.0*, secciones 4.2.1 (particiones de equivalencia) y
  4.2.2 (análisis de valores límite, en su versión de dos valores).
- Myers, G. J., Sandler, C. y Badgett, T. (2011). *The Art of Software Testing* (3.ª ed.), capítulo 4. Wiley.
