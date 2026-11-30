---
tipo: decision
id: D-131j
fecha: 2026-11-30
autor: jose
estado: vigente
tema: alcance
---
# D-131j · El invitado solo se une a salas por código
- Jose decidió (2026-11-30, D-G1 de la propuesta del CU-03):
  - El invitado llega al menú principal y desde ahí solo puede unirse a una sala con su código.
  - Dentro de la sala marca «listo» y sale. En la partida hace todo lo normal: jugar, chatear, abandonar y ofrecer tablas.
  - No crea salas, no busca partida, no ve el ranking, el historial ni las tarjetas, no tiene amigos ni chats, y no entra a Ajustes.
  - Como nunca es anfitrión, `KickPlayer`, `ChangeOptions` y `StartMatch` lo rechazan con `NotHost` sin cambios.
  - Acota CU-03 RN-05, que también le deja crear salas, ver su historial y ver tarjetas. También acota D-126a y D-127a, que son de Angel y no se editan (T-53j).
- porqué: José, responsable del CU-03, quiere el invitado más chico posible. Técnica: mínimo privilegio (OWASP Cheat Sheet Series Team, s. f., *Authorization cheat sheet*).
- Claude eligió (sin aprobar):
  - «Cómo jugar» sigue visible para el invitado, porque es ayuda local.
  - `GetPhoto` sigue abierto, porque es de solo lectura.
- descartado: el CU-03 completo (RN-05); y la autorización por políticas de ASP.NET Core, que no encaja con el token propio.
- dónde vive: PR Arclyne/bastion#51, rama `guest-account`, commit `f412b43`, sin fusionar. `MainMenuView.AddGuestControls` y `ISessionVerifier.VerifyRegistered` (lotes 5a y 7).
