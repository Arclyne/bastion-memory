---
tipo: tarea
id: T-54j
fecha: 2026-11-30
autor: jose
estado: pendiente
grupo: proyecto
---
# T-54j · Dejar de enviar el chat global a los invitados
- porqué: con el lote 5a, `OpenLobbyChat` y `SendChatMessage` rechazan al invitado ([[D-134j-el-servidor-rechaza-al-invitado-operacion|D-134j]]). Pero `Subscribe` sigue abierto, y `NotificationChannelRegistry.Broadcast` manda cada línea del chat global a todos los canales, invitados incluidos. `CountListeners` también los cuenta. Un cliente alterado puede leer el chat global; el cliente oficial del invitado no lo muestra ([[D-136j-el-menu-del-invitado-es-mainmenuview|D-136j]]).
- José eligió (2026-11-30) dejarlo como riesgo aceptado y resolverlo aparte. El motivo: lo que se ve es público para cualquier registrado, y el arreglo toca el registro de canales del Host, que es concurrente y no tiene pruebas.
- propuesta, sin aprobar:
  - `ConnectedPlayer` gana `IsGuest` (`init`), que llena `SessionVerifier.Verify`.
  - El registro guarda qué cuentas son de invitado, y `Broadcast` y `CountListeners` las saltan.
  - Al registrar, reemplazar y quitar un canal, el conjunto de invitados se mantiene en orden.
- avance (2026-12-30, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#124, sin fusionar; borrar esta tarea cuando se fusione.
- hecho cuando: un invitado suscrito no recibe `ChatMessageNotification` del chat global, el conteo de conectados del chat no lo incluye, y hay pruebas del registro de canales.
- bloqueada por: nada. Va después de [[T-48j-construir-cu-03-en-ocho-lotes|T-48j]].
