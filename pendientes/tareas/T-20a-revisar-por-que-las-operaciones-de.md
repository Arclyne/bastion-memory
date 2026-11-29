---
tipo: tarea
id: T-20a
fecha: 2026-11-23
autor: angel
estado: pendiente
grupo: estandar
---
# T-20a · Revisar por qué las operaciones de servicio guardan su llamada en Func
- hecho cuando: Angel (y José, si cambia algo) revisó por qué cada operación de servicio WCF guarda su llamada en una variable `Func<…>` (`Func<RoomState> joinRoom = () => JoinRoomInRequestScope(…)` en `RoomService.JoinRoom`) y lo confirmó o lo cambió; [[D-058j-r-44-una-operacion-de-servicio|D-058j]] quedó con su campo `reglas: E-NN` o se anotó por qué no lleva.
- la justificación que se dio (Claude, 2026-11-23, sin revisar con José): `Translate…Failures` tiene que ejecutar la operación dentro de su `try`; si recibiera el resultado ya calculado, la excepción saldría antes y nadie la traduciría. `Func` porque devuelve un valor (`Action` para las `void`, D-059j). En variable y no en línea por [[D-013j-journal-d-06-la-prioridad-es|D-013j]].
- por revisar: Rider sugiere `Use local function` (IDE0039). El estándar no habla de funciones locales y el `.editorconfig` no configura IDE0039. Descartado por ahora: la función local se llamaría igual que el método público (`JoinRoom` dentro de `JoinRoom`).
- origen: Angel, 2026-11-23, al revisar `RoomService.JoinRoom`.
- bloqueada por: nada.
