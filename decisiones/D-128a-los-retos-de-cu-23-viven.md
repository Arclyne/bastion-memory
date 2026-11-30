---
tipo: decision
id: D-128a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: construir
---
# D-128a · Los retos de CU-23 viven en memoria y apartan la plaza un minuto
- Angel decidió (2026-11-29): hacer CU-23 junto con CU-26, siguiendo el estándar y con Fable como asesor.
- porqué: es Must y era el último caso del menú sin código además de CU-03.
- Claude eligió (sin aprobar):
  - los retos viven en memoria dentro de la sala (`WaitingRoom.Invitations`), igual que plazas y expulsados (REQ D-24); no se guarda nada en la base (Q-19a);
  - un reto aparta una plaza durante `RoomPolicy.InvitationLifetime`; nadie entra con código a esa plaza y el anfitrión no puede cambiar a un modo con menos plazas;
  - se reta desde el menú de acciones del amigo («Retar a jugar», solo si está conectado); si el jugador no está en sala se abre la hoja de crear sala en modo reto y la sala se crea al enviar; si ya es anfitrión se reta con los ajustes de su sala; si es invitado en sala ajena o la sala no tiene plaza libre se avisa sin llamar al servidor;
  - el servidor rechaza si no son amigos, el amigo no está conectado, está en partida, buscando o en sala, o ya tiene un reto de ese anfitrión (dice cuántos segundos le quedan);
  - el invitado ve un aviso arriba con anfitrión, modo, reloj y cuenta regresiva por segundo, y «Rechazar»/«Aceptar»; varios retos hacen fila; aceptar busca la sala por el apodo del anfitrión en memoria;
  - cuando el invitado entra a una sala (aceptando, con código o creando la suya) se terminan sus otros retos; si se desconecta, también; si el anfitrión cierra la sala, se retiran sin avisar al anfitrión;
  - el anfitrión ve «X rechazó tu reto» o «Tu reto a X ya no está disponible»; el asiento reservado dice «Reto enviado» sin cuenta regresiva;
  - un servicio en segundo plano revisa cada segundo los retos vencidos.
- descartado (por ahora, T-41a): aceptar cancelando la búsqueda (FA-09), retar desde la tarjeta de otro jugador, «Retar a otro amigo» en el aviso, recordar el último modo y reloj, y el anillo de 60 s del asiento del prototipo.
- dónde vive: rama «match-history», PR Arclyne/bastion#49 (92c4c5b, abierto). Dominio: `RoomInvitation`, `WaitingRoom`. Aplicación: `FriendInvitationService`, `RoomRegistry`, `RoomKeeper`, `RoomPlayerVerifier.VerifyPlayerCanBeInvited`. Contrato: `IRoomInvitationService`, `RoomInvitationNotification`, `RoomInvitationEndedNotification`, `RoomState.Invitees`. Host: `RoomInvitationService`, `RoomInvitationExpiryService`, `NotificationChannelRegistry`. Cliente: `IRoomInvitationClient`, `RoomInvitationViewModel`, `RoomInvitationToast`, `PrivateRoomViewModel.ChallengeFriend`, `FriendActionsViewModel.RequestChallenge`. Pasan las 1,850 pruebas (2026-11-29); la primera corrida falló una prueba porque usaba un código de amigo con «L», que no está en `FriendCodePolicy.Alphabet`. Nadie ha abierto el juego (T-42a).
