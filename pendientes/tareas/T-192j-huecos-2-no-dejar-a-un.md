---
tipo: tarea
id: T-192j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-192j · Huecos 2: no dejar a un jugador en sala y en cola a la vez
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/12-busqueda-salas-concurrencia.md`, H1 y N1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, muy raro (alta en el peor caso: pierde una clasificatoria por reloj, con elo)
- qué pasa: buscar revisa que no esté en sala, y entrar a una sala revisa que no esté buscando, pero cada lado revisa solo lo suyo y en momentos distintos. Dos peticiones propias en el mismo viaje de red pasan las dos revisiones. Además, los emparejados salen de la cola antes de que exista su partida, y buscar no retira los retos pendientes: en esos milisegundos el jugador puede aceptar un reto recibido antes. Ni el inicio de la partida privada ni el de la clasificatoria revisan cola, sala ni partida sin terminar, y la segunda partida no la recibe nadie en el cliente.
- qué piden los casos de uso: CU-09 PRE-03, CU-10 RN-02, CU-11 PRE-02.
- propuesta (Claude eligió, sin aprobar): una sola revisión, bajo un mismo candado, de «libre para jugar» (sin sala, sin búsqueda, sin partida en curso) al buscar, entrar a sala, aceptar un reto e iniciar cualquier partida; buscar retira los retos pendientes.
- código (desde `bastion/src/`): `Bastion.Server.Application/Matchmaking/Search/MatchmakingPlayerVerifier.cs:54-57`; `Matchmaking/Search/MatchSearchService.cs:53`; `MatchmakingPool.cs:130-134`; `RankedMatchCreator.cs:39-95`; `Rooms/RoomPlayerVerifier.cs:91-94`; `Rooms/PrivateMatchCreator.cs:32-54`; `Bastion.Client/Screens/Navigator.cs:198-206`.
- relacionado: «cancelar la búsqueda solo cuando el servidor confirma» (resuelta en el PR #129), «no buscar otro modo con una búsqueda viva» (resuelta en el PR #129).
- variante con sanción (segunda revisión, caso 16, confirmado por Fable, media, muy raro): si la sanción cae entre emparejar y guardar la partida, ni la salida de la cola ni el abandono por sanción encuentran al sancionado y la partida se crea igual; él evita la pena de abandono y, si cortó antes de guardar, el rival espera el reloj completo (`Bastion.Server.Host/Reports/ReportService.cs:107`; `Matches/Abandonment/MatchAbandonmentService.cs:55-59`). El mismo arreglo de raíz lo cubre si la sanción también pasa por el candado común.
- avance (2027-01-01): en el PR Arclyne/bastion#129, fusionado el 2027-01-02, la búsqueda revisa otra vez la sala y la partida después de entrar a la cola ([[D-373j-la-ultima-busqueda-reemplaza-a-la|D-373j]]). Falta lo mismo del lado de las salas, los retos pendientes y la variante con sanción.
- avance (2027-01-01): los emparejados ya no salen de la cola antes de que exista su partida (mismo PR, [[D-375j-si-la-partida-no-se-guarda|D-375j]]).
- avance (2027-01-01): resuelto en parte en el PR Arclyne/bastion#130, fusionado el 2027-01-02. Las salas ya revisan también la cola, y aceptar un reto pasa por ahí ([[D-384j-un-jugador-esta-en-una-sala|D-384j]]). Falta la variante con sanción.
- hecho cuando: un jugador nunca está a la vez en sala, en cola o en dos partidas
- bloqueada por: nada
