---
tipo: decision
id: D-194a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-194a · Notas sueltas de Qodana del PR 69
- sobre: 6.2, E-56, 2.6, 9.4.2
- Angel decidió (2026-12-04): de las 7 notas sueltas que quedaban del PR #69:
  - Se cambian:
    - los 6 candados `object` del servidor pasan a `System.Threading.Lock` (.NET 9), y `MatchGate` usa `ConcurrentDictionary<int, Lock>`;
    - `RequireSmtpPort` pasa a `smtpPort is <= IPEndPoint.MinPort or > IPEndPoint.MaxPort`, la misma forma de rango que usa `JpegOrientationReader`;
    - `UnknownNotification` pasa a `: Notification;` y se mueve al final de `TestNotificationCallback`, donde la 6.2 pone los tipos anidados (estaba entre los métodos);
    - `FakeSessionVerifier` pasa sus tres `= []` a inicializadores de campo, como el ejemplo de la 2.6, y pierde el constructor.
  - Se quedan:
    - `TryAdd` en `RoomRegistry.TryRegister`, porque escondería una inserción dentro del `if`;
    - el patrón de propiedades `{ IsConnected: false, HasEnded: false }`, porque el código no usa esos patrones y `!a && !b` se lee como frase;
    - `Session.ExpiresAt` sigue con `private set`, como las otras 10 propiedades de la entidad que guarda EF.
- porqué: `Lock` es el tipo que Microsoft recomienda para exclusión mutua desde .NET 9. Es más rápido que un `object` y no se puede usar por error como objeto cualquiera.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: rama `qodana-remaining-notes`, commits 01d8e4a, ab3ec3a y 3ac587a, PR #73.
