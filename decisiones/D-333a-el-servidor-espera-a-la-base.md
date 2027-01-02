---
tipo: decision
id: D-333a
fecha: 2026-12-22
autor: angel
estado: vigente
tema: servidor
---
# D-333a · El servidor espera a la base antes de arrancar
- sobre: `Program`, `DatabaseStartupWaiter`, `DatabaseConnection`; protege lo que pide [[D-093a-la-reconexion-se-arma-con-la|D-093a]] al arrancar.
- Angel decidió (2026-12-22): si la base no responde al arrancar, el servidor espera y reintenta solo; no recupera partidas, no pone en marcha los relojes ni abre el puerto hasta que conteste. Solo aplica al arranque.
- porqué: sin base, `MatchConnectionWatcher` y `RoomCleanupService` fallaban una vez y no lo repetían. Al volver la base, el reloj podía cerrar por tiempo una partida que nadie pudo jugar (deducido del código, sin reproducir). La recuperación falló 4 veces en la bitácora local.
- Claude eligió (sin aprobar):
  - reintentar cada `DatabaseStartupWaiter.RetryIntervalSeconds`, con un límite por intento de `DatabaseConnection.AttemptTimeoutSeconds`, porque SqlClient insiste por dentro hasta agotar su límite;
  - un solo `ERROR` por espera: si la causa cambia a mitad (de base apagada a contraseña incorrecta), no se vuelve a registrar;
  - conexión sin pool, para que un fallo recordado por el pool no retrase el siguiente intento;
  - esperar en `Program` antes de `StartAsync` y no en un `IHostedService`: al detener el servidor en la espera, este registraba un `FATAL` falso (visto). `Main` pasa a ser asíncrono;
  - sin excepción propia: se captura `DbException`, como en `FriendPresenceReporter`.
- descartado: cerrar el servidor con un error claro (hay que volver a arrancarlo a mano); arrancar igual y reintentar las dos tareas (los relojes tendrían que esperarlas).
- probado (2026-12-22): pasan las pruebas de todos los proyectos. En vivo: servidor arrancado con Docker apagado, puerto cerrado, y al encender `bastion-sql` arrancó solo; detenido durante la espera, sin `FATAL`. Sin probar: el mensaje en el juego y una partida en curso (había 0).
- dónde vive: rama local `wait-for-database`, commit f6a0b1ba, sin push. José no lo ha visto.
