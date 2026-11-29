---
tipo: tarea
id: T-21a
fecha: 2026-11-23
autor: angel
estado: pendiente
grupo: probar
---
# T-21a · Comprobar en qué hilo sigue un view model después de await
- hecho cuando: se comprobó en una corrida real del juego en qué hilo corre el código que sigue a un `await Task.Run(...)` en un view model (por ejemplo `JoinDialog.Close()` y `ShowRoom(room)` en `PrivateRoomViewModel.JoinWithCode`); si no es el hilo del juego, se decidió con Angel cómo regresar a él y se aplicó en todos los view models con el mismo patrón.
- lo que se sabe (Claude, 2026-11-23, sin abrir el juego): no hay `SetSynchronizationContext` en el código; varios view models guardan `SynchronizationContext.Current` en su constructor (`PrivateRoomViewModel`, `JoinRoomDialogViewModel`, `MatchSearchViewModel`) y `UiThread.Run` ejecuta directo cuando es `null`. Si MonoGame no instala un contexto, la continuación del `await` corre en un hilo del pool y toca la interfaz desde ahí.
- cómo probarlo: registrar `Environment.CurrentManagedThreadId` y `SynchronizationContext.Current` en el hilo del juego y después del `await`, unirse a una sala y comparar. Quitar el registro al terminar.
- origen: Angel, 2026-11-23, al revisar `JoinWithCode`. Pidió revisarlo más a fondo después.
- bloqueada por: nada.
