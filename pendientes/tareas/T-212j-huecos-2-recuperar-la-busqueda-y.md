---
tipo: tarea
id: T-212j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-212j · Huecos 2: recuperar la búsqueda y la sala al reconectar el canal
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/14-busqueda-salas-estado-viejo.md`, H1, H2 y N1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego (los tiempos de TCP y CoreWCF no se midieron).
- gravedad: alta por consecuencia (clasificatoria con elo), poco probable; la causa es común en cortes de Wi-Fi de segundos a unos 3 minutos
- qué pasa: al reconectar, la suscripción nueva reemplaza a la vieja; cuando la vieja falla después, el servidor no encuentra su par y no limpia ni presencia, ni cola, ni salas, ni retos. El cliente, al volver, solo recarga ranking e historial. En una búsqueda: el panel pasa a reposo con «Se perdió la conexión.», el servidor la conserva y «Crear sala», «Unirse» o aceptar un reto dan «Estás buscando partida. Cancela la búsqueda primero.»; si aparece rival, la partida entra con elo. Si el jugador busca con otro modo o reloj, el servidor conserva la búsqueda vieja y el panel muestra la nueva: puede caerle un modo distinto al que ve. Salida que no se ve: pulsar «Buscar partida» trae el panel de vuelta y «Cancelar» funciona; la búsqueda muere sola a los 15 min más 60 s.
- qué pide el caso de uso: CU-09 EX-04 paso 2.
- propuesta (Claude eligió, sin aprobar): al reconectar, el cliente pregunta al servidor por su búsqueda, sala y partida y vuelve a pintar lo que haya; y el servidor, al reemplazar una suscripción, no deja estado del cliente viejo sin dueño. Buscar con otra elección reemplaza la búsqueda vieja o lo dice.
- código (desde `bastion/src/`): `Bastion.Server.Host/Sessions/NotificationChannelRegistry.cs:103-104, 390-406, 438-456`; `Rooms/RoomCleanupService.cs:62-68`; `Bastion.Client/Screens/MainMenu/MainMenuViewModel.cs:200-209`; `MatchSearchViewModel.cs:255-266, 284-289, 332-349`; `Bastion.Server.Application/Matchmaking/Search/MatchSearchService.cs:53`; `MatchmakingPool.cs:15-23`.
- relacionado: «cancelar la búsqueda solo cuando el servidor confirma» (resuelta en el PR #129) (consecuencia), [[T-133j-huecos-aclarar-los-mensajes-de-la|T-133j]] (síntoma; su texto propuesto «…se canceló tu búsqueda…» sería falso en este caso), «dar los 60 segundos de gracia en la sala» (resuelta en el PR #130) (sala), [[T-113j-huecos-reintentar-la-vuelta-a-la|T-113j]] (partida).
- también al abrir el menú por primera vez (segunda revisión, caso 18, confirmado por Fable): entrar en otro equipo o reabrir el juego con el canal viejo vivo deja una búsqueda viva que no se ve; `OpenMainMenu` solo recupera la sala y el contrato no permite consultar la búsqueda propia (`Navigator.cs:304-306`; `IMatchmakingService.cs:32-46`).
- avance (2027-01-01, visto en el juego): la búsqueda y la partida están resueltas en el PR Arclyne/bastion#129, fusionado el 2027-01-02 ([[D-374j-al-volver-la-conexion-el-juego|D-374j]]). Falta la sala, y la búsqueda que queda viva al abrir el menú por primera vez (otro equipo, o reabrir el juego con el canal viejo vivo).
- avance (2027-01-01): resuelto en parte en el PR Arclyne/bastion#130, fusionado el 2027-01-02. La sala se recupera al volver la conexión ([[D-381j-tras-una-respuesta-perdida-el-juego|D-381j]] y [[D-385j-la-sala-guarda-la-plaza-un|D-385j]]). Falta la búsqueda que queda viva al abrir el menú por primera vez.
- hecho cuando: tras un corte corto, la pantalla muestra la búsqueda, sala o partida que el servidor tiene, o el servidor ya las limpió
- bloqueada por: nada
