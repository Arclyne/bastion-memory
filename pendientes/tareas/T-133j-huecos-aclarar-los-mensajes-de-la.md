---
tipo: tarea
id: T-133j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-133j · Huecos: aclarar los mensajes de la búsqueda
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 4); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- una partida aparece sin que el jugador estuviera buscando, sin ningún texto.
- el canal cae mientras busca y dice «Se perdió la conexión.»: «Se perdió la conexión y se canceló tu búsqueda. Vuelve a buscar cuando regrese.»
- «Espera un momento y vuelve a intentarlo.» cuando esperar no lo arregla.
- «Estás buscando partida. Cancela la búsqueda primero.» sin panel ni botón: mostrar el panel, o «Sigues en la cola de búsqueda. Pulsa Buscar partida y luego Cancelar para salir.»
- baja: si falla la creación de la partida, todos salen de la cola y pierden su espera; «Se canceló la búsqueda porque no respondiste a tiempo.» aunque el jugador respondió cerca del límite.
- textos propuestos: Claude eligió, sin aprobar. Iniciar la búsqueda con tiempo agotado está en [[T-114j-huecos-preguntar-como-quedo-una-accion|T-114j]].
- ojo (segunda revisión, caso 14): tras un corte corto la búsqueda puede seguir viva en el servidor; el texto propuesto «…se canceló tu búsqueda…» sería falso ahí. Ver [[T-212j-huecos-2-recuperar-la-busqueda-y|T-212j]].
- más (segunda revisión, caso 33, confirmado por Fable, baja-media, común con el servidor caído): sin red, la búsqueda dice «La búsqueda de partida no está disponible en este momento.» en vez de culpar a la conexión (`MatchSearchViewModel.cs:365-368`).
- avance (2027-01-01, visto en el juego): en la rama local `match-search-form` de Jose, sin subir quedaron los avisos del canal caído, de la falta de conexión y de la sala abierta en otro equipo ([[D-371j-la-busqueda-de-partida-contesta-a|D-371j]]). Falta la partida que aparece sin buscar, «Cancela la búsqueda primero.» sin panel, y las dos de gravedad baja.
- hecho cuando: cada mensaje dice lo que pasó y qué puede hacer el jugador
- bloqueada por: nada
