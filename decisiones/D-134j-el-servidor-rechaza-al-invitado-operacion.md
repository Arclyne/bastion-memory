---
tipo: decision
id: D-134j
fecha: 2026-11-30
autor: jose
estado: vigente
tema: seguridad
---
# D-134j · El servidor rechaza al invitado operación por operación
- Jose decidió (2026-11-30, D-G4 de la propuesta del CU-03):
  - Nace `ISessionVerifier.VerifyRegistered`, que devuelve `ConnectedPlayer` o lanza `GuestAccountException`. `VerifyRegisteredIdentity` comparte con él el rechazo (4.4.1).
  - Cada operación que no es para invitados lo usa en lugar de `Verify`, y su servicio del Host traduce el rechazo a su falla con el motivo `GuestAccount`. Es el patrón de D-103j.
  - Se cierran:
    - `StartSearch` y `CreateRoom`;
    - `AcceptInvitation` y `DeclineInvitation`;
    - `ListMatchHistory` y `GetProfile`;
    - las de `IFriendshipService`, `IConversationService` y `ITwoFactorService`;
    - el chat global, con `ChatChannelForbiddenFault`.
  - Quedan abiertas:
    - `Subscribe`, `KeepAlive` y `LogOut`;
    - `JoinRoom`, `SetReady`, `LeaveRoom` y `FindOwnRoom`;
    - las de `IMatchService`;
    - `SendMatchChatMessage` y `GetPhoto`.
  - Hay una prueba por operación cerrada.
- porqué: las reglas se validan en el servidor, y un cliente alterado no debe poder hacer amigos ni buscar partida como invitado. Seguir el patrón aprobado deja cada rechazo explícito y no cambia el significado de `Verify`, que se usa en 29 lugares.
- descartado: negar por defecto (`Verify` rechaza invitados y `VerifyIncludingGuests` para lo permitido; OWASP Cheat Sheet Series Team, s. f.), porque es un cambio más difícil de revisar. Riesgo aceptado: cada PR debe preguntar «¿esta operación es para invitados?».
- dónde vive: PR Arclyne/bastion#51, rama `guest-account`, commit `f412b43`, sin fusionar. 27 operaciones cerradas con `VerifyRegistered` o `VerifyRegisteredIdentity` (lote 5a) y sus motivos mapeados en el cliente (lote 5b). El chat global sigue llegando por el canal de avisos: [[T-54j-dejar-de-enviar-el-chat-global|T-54j]].
