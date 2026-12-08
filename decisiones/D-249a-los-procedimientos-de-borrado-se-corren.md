---
tipo: decision
id: D-249a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: revision
---
# D-249a · Los procedimientos de borrado se corren con BastionDbContext
- sobre: revisión de clases estáticas de un solo método (grupo H), `Bastion.Server.Adapters/Persistence`
- Angel decidió (2026-12-04): `DeleteProcedure.Run(_context.Database, command)` pasa a `BastionDbContext.RunDeleteProcedure(command)` y se borra `DeleteProcedure`. Cambian `SocialLinkRepository`, `FriendRequestRepository` y `FriendshipRepository`.
- porqué: solo corría un procedimiento sobre el contexto que los tres repositorios ya tienen, y se ahorra un parámetro. Costo aceptado: es la primera operación de `BastionDbContext`, que antes solo tenía `DbSet` y configuración.
- dónde vive: rama `player-directory`, commit 55e9b0c en el Mac, fusionado en main con el PR #85 (2026-12-04, 6a82b78). Compila con 0 avisos y pasan las 2,359 pruebas (555 dominio, 779 servidor, 1,025 cliente).
