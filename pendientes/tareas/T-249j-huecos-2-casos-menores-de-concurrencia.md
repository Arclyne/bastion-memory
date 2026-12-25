---
tipo: tarea
id: T-249j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-249j · Huecos 2: casos menores de concurrencia en lo social
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/41-social-concurrencia.md`, H1, H2 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja, muy raro
- si A y B se envían solicitud el uno al otro a la vez, la segunda choca con `UX_FriendRequest_Pair`, que nadie traduce: el servidor lo registra como error y quien pierde lee «No se pudo enviar la solicitud. Vuelve a intentarlo.» en vez de que cuente como aceptación (CU-21 FA-08, RN-04); al reintentar sí se vuelve amistad. Con una solicitud caducada pasa igual, y un reintento propio tras una respuesta perdida choca con `PK_FriendRequest` (`Bastion.Server.Application/Friends/Requests/FriendRequestService.cs:75-94, 162-174`; `Bastion.Server.Adapters/Persistence/UnitOfWork.cs:30-38, 104-120`; `bastion/database/05_create_friends.sql:159-160`).
- contar y guardar amigos al aceptar va sin transacción ni bloqueo y el cliente deja aceptar dos filas a la vez: con 99 amigos se puede llegar a 101, contra CU-22 POST-04 y RN-02 (`FriendRequestService.cs:124-125, 176-197`; `Bastion.Client/Screens/MainMenu/Friends/Requests/FriendRequestRowViewModel.cs:31-38`).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
