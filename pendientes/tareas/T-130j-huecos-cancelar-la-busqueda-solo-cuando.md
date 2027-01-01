---
tipo: tarea
id: T-130j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-130j · Huecos: cancelar la búsqueda solo cuando el servidor confirma
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 4); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: el panel se cierra al enviar «Cancelar». El servidor puede seguir con el jugador en la cola: ya lo había emparejado, rechazó la cancelación o la llamada se perdió. Si llega la partida, el cliente entra aunque ya no buscaba; si el jugador se fue, pierde por tiempo con elo. Si la cancelación falla, el panel se cierra con «Se perdió la conexión.»
- propuesta (Claude eligió, sin aprobar): cerrar el panel cuando el servidor confirme, como pide CU-09; si falla, «No pudimos confirmar que saliste de la cola. Puede que sigas buscando.», con el panel abierto y «Cancelar» activo.
- código (desde `bastion/src/`): `Bastion.Contracts/Matchmaking/IMatchmakingService.cs:38-39`; `Bastion.Client/Screens/MainMenu/MatchSearchViewModel.cs:216-217, 255-266, 332-337`.
- otra causa (segunda revisión, caso 11, confirmada por Fable): el aviso de búsqueda terminada solo lleva motivo y hora, y el cliente lo aplica a la búsqueda que tenga. Un aviso viejo de «cancelada» que llega después de buscar otra vez deja la pantalla libre con el servidor buscando: crear sala dice «Estás buscando partida. Cancela la búsqueda primero.» y, si aparece rival, entra a una partida (`SearchEndedNotification.cs`; `MatchSearchViewModel.cs:255-266, 314-343`). Alta por consecuencia, muy raro.
- avance (2027-01-01, visto en el juego): resuelta en la rama local `match-search-cancel` de Jose, sin subir ([[D-372j-cancelar-la-busqueda-espera-la-respuesta|D-372j]]). También la otra causa: el aviso de «cancelada» ya no existe, así que no puede llegar tarde. Borrar esta tarea cuando se fusione.
- hecho cuando: el panel solo se cierra cuando el jugador ya no está en la cola
- bloqueada por: nada
