---
tipo: decision
id: D-319a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: estandar
---
# D-319a · Los services del Host llaman a Application en una lambda de una línea y traducen después
- sobre: [[D-315a-los-nombres-del-codigo-no-dicen|D-315a]], E-51 (§5.1.1), [[D-265j-los-services-percall-del-host-reciben|D-265j]], T-108a
- Angel decidió (2026-12-10): quitar los 37 `…ThroughApplication` del Host y los dos `…ThroughService` del cliente, porque solo decían por qué capa pasa la llamada. Cada operación pasa a su traductor de fallas una lambda de una línea con la llamada a Application (`Func<RoomSnapshot> createRoom = () => _privateRoomService.CreateRoom(token, requestedSettings, GetUtcNow());`) y convierte el resultado al contrato en la línea siguiente, fuera del envoltorio.
- porqué: D-315a (ningún nombre dice dirección). La primera propuesta, una lambda de bloque con las dos líneas, rompe E-51; renombrar los privados no dejaba un nombre del dominio que no repitiera el verbo público.
- Claude eligió (sin aprobar): `SessionService.Subscribe` conserva su paso privado (verifica la sesión, registra el canal y avisa la presencia) con el nombre `ConnectPlayer`. `RoomInvitationService`, `ProfileClient` y `RoomInvitationClient` ganan la sobrecarga con `Action` y su `CompleteOperation`, como ya tenían los demás. `TranslateLoginFailures` recibe `Func<LoggedInPlayer>`. Los registros de la bitácora de expulsar e invitar quedan después del envoltorio. En `MatchService` la traducción del contrato ya no corre dentro de `MatchGate` (los snapshots son inmutables).
- descartado: lambda de bloque (E-51); renombrar los privados.
- dónde vive: rama local `domain-names-host-calls` en el Mac, commit 539b18a sobre main 59e9a42 (rebasada el 2026-12-10), subida con el [PR 111](https://github.com/Arclyne/bastion/pull/111) (2026-12-10), fusionado en main ef9854d el mismo día. Compila con los mismos 3 avisos de main (archivos que no se tocaron) y pasan Domain 652, Application 811, Host 857, Client 1892, Contracts 4 e Integration 3. No se probó en el juego.
