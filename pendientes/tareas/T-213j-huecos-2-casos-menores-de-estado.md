---
tipo: tarea
id: T-213j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-213j · Huecos 2: casos menores de estado viejo en salas
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/14-busqueda-salas-estado-viejo.md`, H3, H5, H6 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego (los tiempos de TCP y CoreWCF no se midieron).
- gravedad: baja (el reto perdido, media-baja)
- un reto que llega mientras el retado está desconectado puede encolarse en la suscripción muerta y perderse; el retado reconectado nunca lo ve, ocupa plaza 60 s y no hay operación para consultar retos pendientes (`Bastion.Server.Host/Sessions/NotificationChannelRegistry.cs:355-362, 432-436`; `Bastion.Contracts/Rooms/IRoomInvitationService.cs:33-77`). CU-23 EX-04 y FA-07 aceptan que expire.
- una respuesta tardía de «Buscar partida» pinta el panel de búsqueda junto con la sala; «Cancelar» lo cierra (`Bastion.Client/Screens/MainMenu/MatchSearchViewModel.cs:193, 334-337, 385-396`).
- el resumen de `Bastion.Contracts/Rooms/IRoomService.cs:126` dice que la sala se cierra al salir el anfitrión; el código pasa el anfitrión (D-153a).
- durante un corte corto los amigos lo ven conectado y reciben un «conectado» repetido al volver (`Sessions/SessionService.cs:59`).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
