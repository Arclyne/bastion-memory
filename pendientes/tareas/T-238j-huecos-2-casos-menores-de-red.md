---
tipo: tarea
id: T-238j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-238j · Huecos 2: casos menores de red en lo social
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/39-social-red.md`, H4 y H5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- la recarga del chat general (cada vez que se elige la pestaña Chat) borra la fila «Enviando...» del mensaje propio; si el envío falla después, nadie se entera (`Bastion.Client/Screens/MainMenu/Chat/LobbyChat/LobbyChatViewModel.cs:79, 203-210`).
- la insignia de no leídos cuenta de más al usar «Enviar mensaje» desde un amigo (común) o de menos si llega un aviso durante la carga, hasta volver a elegir la pestaña (`Chat/ChatTabViewModel.cs:172-178, 299-309`; `Friends/FriendsPanelViewModel.cs:398-403`).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
