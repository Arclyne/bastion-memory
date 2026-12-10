---
tipo: referencia
verificado: 2026-12-09 (bloques catch contados en el código y pruebas contadas por nombre, sobre la rama host-isolated-tests; cobertura del cliente medida ese día; IErrorHandler comprobado por reflexión en CoreWCF.Primitives 1.9.1; nada compilado ni escrito en el repositorio)
---
# Propuesta: juntar el manejo de fallas que se repite, para necesitar menos pruebas

Estado: propuesta sin aprobar ([[T-95j-juntar-el-manejo-de-fallas-repetido|T-95j]]), en tres partes que se aprueban por separado. Complementa el [[plan-pruebas-rehecho|plan de pruebas rehecho]]. Esta es la copia compartida. La de trabajo está en `bastion2.0/context/revision-pruebas/propuesta-abstracciones.md` y se vuelve a copiar aquí cada vez que cambia.


Fecha: 9 de diciembre de 2026. Base: la rama `host-isolated-tests`. Es una propuesta; no se cambió nada del
repositorio.

Aquí, «modelo de vista» es la clase que decide qué hace cada pantalla (`LoginViewModel`), y «vista» es la que la
dibuja con Gum (`LoginView`). Las vistas no llevan pruebas unitarias: se prueban abriendo el juego.

## 1. Qué se repite

Busqué bloques iguales en todo el código de producción. El que más se repite es el que convierte una falla en otra:
del servidor a la red, de la red al cliente y del cliente al modelo de vista. Cada clase lo escribe por su cuenta, y
cada operación lo prueba por su cuenta.

| Capa | Lo que se repite | Pruebas que lo revisan hoy |
|---|---|---|
| Clientes de red | Los 16 clientes capturan `CommunicationException` y `TimeoutException` y llaman a la misma traducción; 12 lo hacen con un método `Call` privado idéntico | 66 casos en 17 clases de prueba (conexión perdida, tiempo agotado, falla sin tipo), operación por operación |
| Host | Los 16 servicios de WCF tienen su propia escalera de `catch` para la sesión inválida, la base de datos y su repositorio; las últimas terminan igual: una línea en la bitácora y la misma falla sin tipo | 191 casos en 16 clases: base de datos (58), token nulo (57), sesión inválida (50), repositorios (25) |
| Modelos de vista | 34 modelos de vista capturan las mismas tres fallas del servidor en 50 bloques; 28 también la sesión inválida | 52 casos con nombre de falla en 18 clases. De las 190 cláusulas `catch` de esas fallas, 67 no las cubre ninguna prueba |

En 38 de los 50 bloques de los modelos de vista, la reacción a las tres fallas del servidor es la misma (por
ejemplo, `ReportLoadFailure(ex)`); solo 12 muestran un mensaje distinto para cada una (inicio de sesión,
verificación del correo, registro).

Otras repeticiones que revisé y no vale la pena juntar: la aplicación tiene 12 bloques `try` en 8 clases, con
excepciones distintas; las tareas de fondo del Host capturan cada una lo suyo.

El estándar ya pide esto (4.4.1): si la lógica se repite en dos o más métodos, se extrae a un método reutilizable.

## 2. Por qué juntar el código quita pruebas

Hoy, para cubrir todas las ramas de una escalera de `catch`, hace falta una prueba por cláusula y por clase, porque
cada cláusula es una línea distinta. Si la escalera vive en una sola pieza, se prueba una vez ahí. Cada clase que la
usa solo prueba lo que decide ella misma: su resultado correcto, sus rechazos propios y, una vez por clase, que de
verdad usa la pieza común.

Esto afina la regla del [[plan-pruebas-rehecho|plan]] (una prueba por método y resultado esperado): cuenta solo los resultados que decide el
método. Los que decide la pieza común se prueban en la pieza común.

## 3. Las tres propuestas

### A. Clientes de red: el canal maneja las fallas de conexión

**Hoy**, 12 clientes repiten esto y los otros 4 lo escriben casi igual:

```csharp
private TResult Call<TResult>(Func<IRoomInvitationService, TResult> operation)
{
    try
    {
        return _channel.Call(operation);
    }
    catch (CommunicationException ex)
    {
        throw ToServiceCallException(ex);
    }
    catch (TimeoutException ex)
    {
        throw ToServiceCallException(ex);
    }
}
```

**Propuesta:** el canal recibe la traducción y hace el `try` una sola vez.

```csharp
public interface IServiceChannel<TContract>
    where TContract : class
{
    TResult Call<TResult>(Func<TContract, TResult> operation, Func<Exception, Exception> translateFailure);
}
```

```csharp
RoomState state = _channel.Call(inviteFriend, ToServiceCallException);
```

Cada cliente se queda solo con la traducción de sus fallas propias, como los rechazos de sala. Los clientes sin
fallas propias pasan directamente `ServiceFailureTranslator.ToServiceCallException`.

- **Ventajas:** quita 16 bloques iguales y es el cambio más mecánico de los tres. Las fallas de conexión se prueban
  una vez, en el canal.
- **Desventajas:**
  - Cambia la interfaz del canal y su objeto falso de las pruebas (`FakeServiceChannel`).
  - Hoy el objeto falso llama a la operación sin `try`. Tendría que usar la misma pieza que el canal real, o las
    pruebas de cada cliente dejarían de ver su traducción.
- **Técnica y fuente:** construir la excepción en un solo lugar. Microsoft Learn, *Best practices for exceptions*,
  sección «Use exception builder methods».
  <https://learn.microsoft.com/en-us/dotnet/standard/exceptions/best-practices-for-exceptions>
- **Alternativa descartada:** un decorador del canal que traduzca todas las fallas. Cada cliente tiene fallas
  propias, y el decorador tendría que conocerlas todas.

### B. Host: una frontera para la sesión y un manejador de errores de CoreWCF

**Hoy**, cada servicio repite una escalera como la de `RoomService.TranslateRoomFailures`: sesión inválida, invitado,
rechazo de sala, código de sala no disponible, repositorio de salas, repositorio de partidas y base de datos. Las
últimas cuatro hacen lo mismo: una línea en la bitácora y la falla sin tipo «The server could not complete…».

**Propuesta, en dos partes:**

1. **Las fallas del servidor van a un `IErrorHandler` de CoreWCF**, registrado una sola vez para los 16 servicios.
   - `ProvideFault` convierte la base de datos y los repositorios en la falla sin tipo.
   - `HandleError` escribe la bitácora y devuelve `true`, para que el canal siga abierto, como hoy.
   - Los servicios dejan de capturar esas fallas.
2. **El token y la sesión pasan por una frontera común.**
   - El servicio le da a la frontera el token tal como llega y la operación.
   - La frontera revisa el token y convierte la sesión inválida.
   - Al servicio solo le quedan sus rechazos propios.

```csharp
public RoomState JoinRoom(string? sessionToken, string? code)
{
    Func<string, RoomState> joinRoom = token => JoinRoomThroughApplication(token, code ?? string.Empty);
    return _faultBoundary.Run(sessionToken, joinRoom);
}
```

La frontera se crea por servicio con su traducción de rechazos y toma el nombre de la operación con
`[CallerMemberName]`. Así queda en tres parámetros (2.2.2).

- **Ventajas:**
  - Es la pieza que WCF tiene para esto.
  - Comprobé que `CoreWCF.Dispatcher.IErrorHandler` viene en la versión 1.9.1 que usa el proyecto, con
    `ProvideFault`, `HandleError` y `ChannelDispatcher.ErrorHandlers`.
- **Desventajas:**
  - La sesión inválida no puede ir al manejador. Es una falla con tipo, y para crearla en `ProvideFault` habría que
    armar a mano la acción exacta de su contrato. Por eso se queda en la frontera.
  - Las pruebas del Host crean los servicios sin CoreWCF. Que el manejador esté registrado se comprueba en el juego.
  - Si una operación nueva no usa la frontera, ninguna prueba lo nota; lo cuida la revisión del código.
  - Toca los mismos servicios que la tarea de Angel de pasar a Application la lógica que vive en el Host.
- **Fuentes:**
  - Microsoft Learn, *IErrorHandler Interface*.
    <https://learn.microsoft.com/dotnet/api/system.servicemodel.dispatcher.ierrorhandler>
  - Microsoft Learn, *Error handling* (WCF).
    <https://learn.microsoft.com/en-us/dotnet/framework/wcf/feature-details/error-handling>
- **Alternativa:** solo la frontera, sin `IErrorHandler`. Es más fácil de probar, pero cada servicio sigue
  capturando la base de datos y sus repositorios. Quitaría unas 60 pruebas menos.

### C. Modelos de vista: un ejecutor de pedidos al servidor

**Hoy**, cada modelo de vista repite algo así:

```csharp
catch (InvalidSessionException ex) { ... }
catch (ServerErrorException ex) { ... }
catch (ConnectionLostException ex) { ... }
catch (ServerUnreachableException ex) { ... }
catch (ObjectDisposedException) { ... }
```

**Propuesta:** una clase inyectada hace el pedido, escribe la bitácora y devuelve qué pasó: completado, error del
servidor, conexión perdida, servidor inalcanzable, sesión terminada o pantalla cerrada.

```csharp
ServerRequestOutcome outcome = await _serverRequests.RunAsync(loadPage);
```

El modelo de vista decide qué mostrar:

- En los 38 bloques que reaccionan igual, revisa una sola condición: si el pedido se completó.
- En los otros 12, usa un `switch` con un método por caso (como pide la regla de retornos simples).
- Sus rechazos propios, como `RankingRejectedException`, los sigue capturando él.

- **Ventajas:** las 190 cláusulas se vuelven un ejecutor con unas 7 pruebas, más una o tres pruebas por bloque. Las
  67 cláusulas sin cubrir desaparecen en lugar de necesitar pruebas nuevas.
- **Desventajas:**
  - Es el cambio más grande: toca 34 modelos de vista, y cada grupo se tiene que probar en el juego.
  - La reacción a la sesión terminada no es igual en todos (34 formas distintas), así que el ejecutor solo la
    informa y el modelo de vista sigue decidiendo.
- **Técnica y fuente:** la misma de la propuesta A, más inyección por constructor (10.1.1).
- **Alternativa descartada:** una clase base para los modelos de vista. Algunos ya heredan de otra clase.

## 4. Cuánto reduce las pruebas

Se cuenta sobre el [[plan-pruebas-rehecho|plan actual]], que ya aplica la combinación de técnicas. Los números de hoy salen de los nombres
de las pruebas y de la cobertura medida. Los de las columnas «con el plan» y «con la propuesta» son estimados.

| | Hoy | Con el plan | Con el plan y la propuesta |
|---|---|---|---|
| Clientes de red | 66 casos | unos 40 | unos 20 (unas 4 del canal y una por cliente) |
| Host | 191 casos | unos 140 | unos 30 (unas 8 del manejador, 5 de la frontera y una por servicio) |
| Modelos de vista | 52 casos con nombre de falla; 123 cláusulas cubiertas | 190 pruebas, una por cláusula, para cubrirlas todas | unas 80 (7 del ejecutor, 38 de un caso y 12 de tres casos) |

En total serían **unos 230 casos menos que con el plan** (entre 180 y 260): de unos 3,620 a unos 3,390. Los
métodos de prueba bajarían de unos 2,800 a unos 2,580.

La cobertura no baja: el código pierde las ramas repetidas, y las que quedan en la pieza común se cubren todas.

## 5. Orden y lo que hace falta aprobar

1. **A, clientes de red.** Es el más chico y mecánico.
   - Prueba en el juego: entrar, crear una sala, y apagar el servidor a mitad de una partida.
2. **B, Host.** Antes hay que hablar con Angel por su tarea sobre la lógica del Host.
   - Prueba en el juego: forzar una falla de base de datos y una sesión vencida.
3. **C, modelos de vista.** Por grupos, cada grupo con su prueba en el juego.

A y B cambian código cuyas pruebas se escribieron en los lotes 1 a 8, igual que el lote 15 del plan. Si se aprueban,
conviene hacerlas justo antes del lote 15. C va antes de los lotes 13 y 14, para no escribir dos veces las pruebas de
los modelos de vista.

Cada paso cambia código de producción. Necesita tu aprobación y la prueba en el juego antes del commit. Las tres
fuentes son de Microsoft Learn, así que cumplen la regla de Angel de citar solo documentación oficial.
