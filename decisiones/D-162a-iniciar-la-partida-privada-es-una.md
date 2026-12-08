---
tipo: decision
id: D-162a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: revision
reglas: E-07
---
# D-162a · Iniciar la partida privada es una acción más de la sala
- sobre: CU-10, CU-11 y CU-12 (salas privadas), D-161a
- Angel decidió (2026-12-03): iniciar la partida de una sala sigue el mismo camino que crear, unirse, listo, opciones, expulsar y salir: `RoomService` (Host) → `PrivateRoomService.StartMatch` → `RoomKeeper.StartMatch` → `RoomRegistry.StartMatch` + `PrivateMatchCreator`. Se quitan `RoomMatchService`, `IRoomMatchService`, `RoomMatchStarter` e `IRoomMatchStarter`, y sus pruebas pasan de `TestRoomMatchService` a `TestPrivateRoomService`.
- porqué: el profesor observó que el código está demasiado granular, casi a nivel de método. Esas cuatro piezas solo pasaban la llamada; existían porque `PrivateRoomService` no podía recibir una cuarta dependencia (E-07 antes de D-161a). `RoomKeeper` ya coordinaba el registro en memoria, la base y los avisos de la sala, así que crear la partida y avisar `MatchFound` le corresponde; su constructor pasa de 3 a 5 dependencias.
- Claude eligió (sin aprobar): dejar `StartMatch` devolviendo el id de la partida aunque el Host no lo usa, para no cambiar las pruebas; y no poner la lógica directo en `PrivateRoomService`, porque sería la única acción de la sala que se salta a `RoomKeeper`.
- dónde vive: PR Arclyne/bastion#63, fusionado en main el 2026-12-03 (commit `096db3c`). Compila sin errores ni advertencias y pasan las 775 pruebas de `Bastion.Server.Application.Tests` (en la nube y en el Mac). No se abrió el juego.
