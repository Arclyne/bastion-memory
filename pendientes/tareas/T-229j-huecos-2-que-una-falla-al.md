---
tipo: tarea
id: T-229j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-229j · Huecos 2: que una falla al guardar la presencia no deje al jugador en la cola
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/34-transversal-base-caida.md`, H2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable
- qué pasa: al cerrarse el canal de un jugador, el servidor guarda su presencia antes de sacarlo de la cola de búsqueda y de avisar a su partida. Con la base lenta todo eso se retrasa; si sale una excepción que no sea `DbUpdateException`, `DbException` ni `ObjectDisposedException` (por ejemplo, el grupo de conexiones agotado; no comprobado qué lanza SqlClient), el jugador se queda en la cola y la partida no se entera de que se fue. No hay reintentos. Si la base falla al marcar la desconexión en la partida, solo se registra.
- propuesta (Claude eligió, sin aprobar): sacar de la cola y avisar a la partida antes de guardar la presencia, y que el guardado de presencia atrape cualquier excepción.
- código (desde `bastion/src/`): `Bastion.Server.Host/Sessions/NotificationChannelRegistry.cs:450-468`; `Friends/FriendPresenceReporter.cs:46-61`; `Matches/MatchConnectionWatcher.cs:73-77`; `Bastion.Server.Adapters/AdaptersRegistration.cs:105`.
- relacionado: [[T-220j-huecos-2-cancelar-la-busqueda-al|T-220j]] (cola que sobrevive al cierre de sesión).
- otra causa (segunda revisión, caso 27, rama del PR #120, nuevo de Fable, muy raro): con el código por correo, `LastVerificationSentAt` (el único token de concurrencia de la cuenta) cambia con cada envío; si choca el guardado de la presencia, la `ConcurrentChangeException` tampoco se atrapa en `FriendPresenceReporter.cs:46-61` y sale antes de sacar al jugador de la búsqueda y de avisar a la partida. El arreglo de esta tarea lo cubre.
- hecho cuando: una falla al guardar la presencia no impide sacar al jugador de la cola ni avisar a su partida
- bloqueada por: nada
