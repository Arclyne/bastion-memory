---
tipo: decision
id: D-159a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: interfaz
---
# D-159a · Se reporta desde cada mensaje del chat del lobby
- Angel decidió (2026-11-30): hacer el reporte desde el chat del lobby antes que otros pendientes de CU-09; reutilizar el diálogo de D-146a.
- porqué: D-146a dejó fuera el chat del lobby, y es donde más se ve el lenguaje ofensivo.
- Claude eligió (sin aprobar; Fable 5.2 revisó el cliente y se aplicó su observación del encabezado):
  - Cada mensaje ajeno del chat del lobby lleva un botón «Reportar» en su encabezado, junto al autor y la hora. Los mensajes propios no lo llevan, ni el chat de la partida, que ya tiene su botón por rival.
  - El diálogo dice «Desde el chat del lobby» y no adjunta prueba (como desde amigos): el servidor no guarda a qué mensaje se refiere, así que no hace falta script ni cambio de contrato.
  - Cuando hay botón, el nombre del autor tiene ancho fijo y un apodo largo pasa a dos líneas, para que el botón no se salga de la fila.
  - El invitado no ve el botón (tampoco entra al chat del lobby).
- descartado: adjuntar el texto del mensaje como prueba; pediría columna nueva en Report y cambio de contrato.
- dónde vive: `ChatMessageRowView.CreateReportableTemplate`, `ReportDialogViewModel.OpenFromLobbyChat`, `LobbyChatView`, `ChatTabView`, `FriendsPanel`; cadena `ReportFromLobbyChat` (es-MX y en-US). Rama `lobby-chat-report` de Arclyne/bastion (commit 1bdf2a6, con main 787aabb mezclado en c0381c9), PR Arclyne/bastion#60, fusionado en main (eda8882). Pasan las 2,269 pruebas (Domain 521, Application 755, Client 993); nadie lo ha abierto en el juego (T-71a).
