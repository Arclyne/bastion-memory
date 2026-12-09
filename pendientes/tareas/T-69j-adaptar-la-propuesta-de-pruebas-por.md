---
tipo: tarea
id: T-69j
fecha: 2026-12-08
autor: jose
estado: pendiente
grupo: construir
---
# T-69j · Adaptar la propuesta de pruebas por lotes a adaptadores de prueba
- porqué: José pidió (2026-12-08) que las pruebas sigan el camino del hexágono con adaptadores de prueba que usen las mismas interfaces que los reales ([[D-157j-las-pruebas-entran-por-el-contrato|D-157j]]). El plan de [[D-156j-las-pruebas-de-comunicacion-se-proponen|D-156j]] se rehízo desde el lote 2.
- estado (2026-12-09):
  - lotes 1 y 2 con commit en la rama local `communication-tests` (lote 2: [[D-262j-los-motivos-de-rechazo-se-prueban|D-262j]] a D-264j);
  - lote 3 rehecho con [[D-254a-cada-capa-se-prueba-aislada-con|D-254a]] ([[D-269j-cada-service-del-host-se-prueba|D-269j]]): el Host aislado con un fake a mano del puerto, en la rama local `host-isolated-tests` (sale de `host-constructor-ports`). Ya no se usa la prueba modelo de [[propuesta-pruebas-adaptadores]].
  - lote 4 en la misma rama ([[D-270j-los-services-de-cuentas-del-host|D-270j]]): los cinco services de cuentas, 181 casos. José aprobó los lotes 3 y 4 y quedaron en un commit (2026-12-09), sin push.
  - lote 5 en la misma rama ([[D-271j-los-services-sociales-del-host-se|D-271j]]): los seis services sociales, 276 casos. José lo aprobó y quedó en un commit (2026-12-09), sin push.
  - lote 6 en la misma rama ([[D-272j-los-services-de-salas-y-partidas|D-272j]]): salas, invitaciones, búsqueda y partidas, 260 casos. José lo aprobó y quedó en un commit (2026-12-09), sin push.
  - lote 7 en la misma rama, con `communication-tests` ya juntada ([[D-273j-los-clientes-de-red-se-prueban|D-273j]]): los 16 clientes de red, `NotificationClient` y `NotificationCallback`, 607 casos. José lo aprobó y quedó en un commit (2026-12-09), sin push.
  - lote 8 en la misma rama ([[D-274j-los-services-en-segundo-plano-y|D-274j]]): lo que faltaba del Host según la revisión de T-90a (los services en segundo plano, `FriendPresenceReporter` y `NotificationChannelRegistry`), 158 casos. José lo aprobó y quedó en un commit (2026-12-09).
  - José pidió subir la rama (2026-12-09): `host-isolated-tests` está en GitHub con el [PR 88](https://github.com/Arclyne/bastion/pull/88) hacia main, con los lotes 1 a 8 y T-88a.
- plan desde el lote 3, sin aprobar (Claude eligió); es el de T-90a:
  3. Host aislado, modelo: `MatchHistoryService` (aprobado, con commit);
  4. Host, cuentas: `Account`, `AccountSettings`, `TwoFactor`, `Registration` y `Session` (18 operaciones; aprobado, con commit);
  5. Host, social: `Friendship`, `Conversation`, `Chat`, `Profile`, `Report` y `Leaderboard` (24; aprobado, con commit);
  6. Host, salas y partidas: `Room`, `RoomInvitation`, `Matchmaking` y `Match` (22; aprobado, con commit);
  7. clientes de red: las operaciones que no tienen prueba (unas 45) y `NotificationClient` (aprobado, con commit);
  8. Host, lo que faltaba: los services en segundo plano, `FriendPresenceReporter` y `NotificationChannelRegistry` (José lo pidió el 2026-12-09; aprobado, con commit);
  9. integración aparte con la aplicación real y el `MockDatabase` (D-254a); no es parte de T-90a.
- choca con: la rama `tests-by-technique` de Angel ([[D-250a-las-pruebas-siguen-una-tecnica-por|D-250a]], sin subir) cambia 60 archivos de `tests/`, quizá algunos de los mismos.
- hecho cuando: los lotes 3 a 8 están aprobados y escritos (es lo que pide T-90a).
- bloqueada por: nada.
