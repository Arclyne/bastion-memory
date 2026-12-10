---
tipo: decision
id: D-297j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: construir
---
# D-297j · El anfitrión ve su aviso de sala llena
- sobre: [[T-98j-decir-menos-en-los-mensajes-del|T-98j]], lote 3 (juntar 14 textos en 4) de la propuesta aprobada en [[D-296j-la-propuesta-de-mensajes-del-cliente|D-296j]].
- Claude eligió (al aplicar el lote): el servidor también responde `RoomFull` cuando el anfitrión reta a un amigo y su sala se llena justo en ese momento (`RoomRegistry.Invite`). Con el texto unido de «Unirse con código», el anfitrión habría leído «Revisa el código o pide uno nuevo», que no tiene sentido para él. Ve el aviso que ya existía, «Tu sala no tiene plazas libres para retar a alguien más.», y el texto unido sale solo en la ventana de unirse (`RoomRejectionText.DescribeJoin`). No hizo falta texto nuevo.
- Jose decidió (2026-12-09): leyó el ajuste en el reporte del lote 3 y respondió «Sí, haz el commit».
- porqué: cada aviso tiene que tener sentido para quien lo lee; el anfitrión no escribió ningún código.
- descartado: un texto nuevo para el anfitrión; darle también el texto unido.
- también en el lote 3: `MatchPlayViewModel.ApplyRejoinedMatch` dejó de devolver cuántas jugadas se perdieron, porque ninguna pantalla lo muestra («Volviste a la partida.»).
- dónde vive: rama `generic-client-messages`, commit 40bfe79 (PR Arclyne/bastion#91); prueba `ChallengeFriend_RoomFilledMeanwhile_ShowsTheRoomFullNotice`.
