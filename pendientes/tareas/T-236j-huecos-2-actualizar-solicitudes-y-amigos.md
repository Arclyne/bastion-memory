---
tipo: tarea
id: T-236j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-236j · Huecos 2: actualizar solicitudes y amigos tras enviar o aceptar
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/39-social-red.md`, H7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media-baja, común (sin falla de red)
- qué pasa: enviar una solicitud no recarga «Enviadas»; las solicitudes solo se cargan al crear el menú o con el aviso de amistad iniciada, y elegir la pestaña no recarga. Aceptar desde el buscador solo recarga amigos y «Recibidas» conserva la fila, que al pulsarla da «Esta solicitud ya no está disponible.». Aceptar desde la tarjeta del jugador no avisa al panel.
- qué pide el caso de uso: CU-21 POST-03 (la solicitud aparece en «enviadas»).
- propuesta (Claude eligió, sin aprobar): recargar solicitudes y amigos tras enviar, aceptar, rechazar o cancelar desde cualquier lugar, y al elegir la pestaña.
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/Friends/AddFriendViewModel.cs:188-195`; `Friends/Requests/FriendRequestsViewModel.cs:137-184, 261-273`; `Friends/FriendsPanelViewModel.cs:219-226, 326-329, 436-440`; `PlayerCardActionsViewModel.cs:36-40, 181-191`; `Bastion.Client/Screens/Navigator.cs:304`.
- hecho cuando: las listas de solicitudes y amigos muestran lo que el jugador acaba de hacer
- bloqueada por: nada
