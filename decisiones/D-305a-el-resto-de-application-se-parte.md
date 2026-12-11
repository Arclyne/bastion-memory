---
tipo: decision
id: D-305a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: arquitectura
---
# D-305a · El resto de Application se parte por subfunción con la regla de D-304a
- sobre: `Bastion.Server.Application` completo (aplica D-251a y D-304a); SAD §4.1, E-55, E-58
- Angel decidió (2026-12-10): aprobó el orden por subfunción de Accounts y pidió aplicarlo a todo Application con la regla de D-304a (se parte una carpeta solo si pasa de ~20 archivos y salen al menos dos subfunciones de 3 o más archivos; en la raíz queda lo que usan varias subfunciones o código de fuera). Quedan:
  - `Friends`: `Requests` (5), `Roster` (6), `Presence` (4), `Search` (6); raíz: `IFriendshipRepository`, `IFriendRequestRepository`, `IFriendNotifier`, `FriendshipRejection(+Exception)`.
  - `Chat`: `LobbyChat` (7), `MatchChat` (4); raíz: líneas, moderador, limitador y rechazos (9).
  - `Matchmaking`: `Search` (6), `Pool` (6), `Creation` (5); raíz: `IMatchmakingNotifier`, `MatchPairing`, `SearchEndReason`.
  - `Rooms`: solo `Invitations` (8); `RoomRegistry` y `RoomKeeper` quedan en la raíz.
  - Profiles (18) y las demás carpetas no se parten.
- porqué: el mismo de D-304a: carpetas de 4 a 8 archivos con su `*Service` a la vista. Nombres que evitan choques: `Roster` y no `List` (taparía `List<T>` dentro del namespace), `LobbyChat`/`MatchChat` y no `Lobby`/`Match` (`Match` es un tipo del dominio).
- Claude eligió (sin aprobar): los grupos y nombres de cada subcarpeta. En `Rooms/Invitations` las dependencias van en los dos sentidos (el registro de salas guarda las invitaciones); se aceptó porque igual reúne todo lo de invitar. Las pruebas no se mueven (igual que en Matches y Accounts).
- descartado: subcarpetas por tipo (D-251a); partir Profiles (no pasa de 20).
- dónde vive: parche `partir-accounts/partir-resto-application.patch` de la carpeta del proyecto, encima de D-304a: 57 archivos movidos y 83 con `using` ajustados (Application, Adapters, Host y sus pruebas; dos alias `using … = …RoomInvitationEndReason` corregidos a mano). En la nube compila sin avisos nuevos (también con IDE0005 en las pruebas) y pasan Application.Tests 811, Host.Tests 857, Adapters.Tests 28, Persistence.Tests 29 e Integration.Tests 3. Sin commit. En el Mac: rama split-accounts-folder, cambios en el índice; compila y pasan Application.Tests 811 y Host.Tests 857.
