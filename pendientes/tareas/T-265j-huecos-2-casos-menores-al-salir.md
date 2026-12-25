---
tipo: tarea
id: T-265j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-265j · Huecos 2: casos menores al salir de las pantallas sociales
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/46-social-salidas.md`, H3 a H5 y N2, N3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja (baja-media el primero)
- la franja de aviso de sala queda encima del aviso emergente de solicitud y no caduca sola; no se sabe quién recibe el clic. La franja de sala y la de ajustes de sala comparten posición y se enciman (`MainMenuView.cs:136, 741, 788-794, 917-921`; `Rooms/RoomNoticeStrip.cs:13-34`; `Rooms/PrivateRoomViewModel.cs:565-568`). Prueba en el juego propuesta (sin correr, pide el OK de José): en una sala, provocar «Solo el anfitrión puede retar amigos a esta sala.», recibir una solicitud de otra cuenta y pulsar donde estaría «Aceptar».
- cambiar de pestaña no cierra el menú de acciones de un amigo (falta ver en el juego si tapa el campo del chat), y «Retar a jugar» usa la presencia de cuando se abrió (`Friends/FriendsPanelViewModel.cs:219-226, 411-422`; `Friends/Roster/FriendActionsViewModel.cs:104`).
- abrir otra conversación borra el texto privado sin aviso; el aviso «No se envió: escribe entre 1 y 200 caracteres.» pasa a la siguiente conversación si el borrador ya estaba vacío; reabrir el panel vacía la búsqueda, y una búsqueda o un error de «Agregar» en camino pueden caer en el buscador vacío (`Chat/PrivateChat/PrivateConversationViewModel.cs:153`; `Chat/ChatComposerViewModel.cs:33-38`; `Friends/Search/AddFriendViewModel.cs:90-92, 167-174, 212-216`).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
