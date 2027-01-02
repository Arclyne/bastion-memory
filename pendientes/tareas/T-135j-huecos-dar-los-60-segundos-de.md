---
tipo: tarea
id: T-135j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-135j · Huecos: dar los 60 segundos de gracia en la sala
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: un corte breve lo saca de la sala al instante, aunque CU-10 pide esperar 60 s y conservar la plaza. Si el cliente se reconecta antes de que el servidor note la caída, el servidor lo sigue teniendo en la sala pero su pantalla dice «Saliste de la sala porque se perdió la conexión.»
- propuesta (Claude eligió, sin aprobar): esperar los 60 s; mientras, «Se perdió la conexión. Estamos comprobando si sigues en la sala.»; al reconectar, preguntar por la sala y por la partida en curso.
- otra parte (segunda revisión, caso 14, confirmado por Fable, media): tras un corte corto, el miembro ve «Saliste de la sala porque se perdió la conexión.», la pantalla tira los avisos de la sala y «Salir» exige estar en sala, así que no tiene cómo salir: lee «Ya estás en una sala.» o «Sal de tu sala privada antes de buscar partida.» (`PrivateRoomViewModel.cs:527, 867-870, 961-975`). La causa común (el servidor no limpia al reemplazar la suscripción) es [[T-212j-huecos-2-recuperar-la-busqueda-y|T-212j]].
- avance (2027-01-01): resuelta en el PR Arclyne/bastion#130, abierto y sin fusionar ([[D-385j-la-sala-guarda-la-plaza-un|D-385j]]). Se borra cuando se fusione.
- hecho cuando: un corte breve no saca al jugador de la sala y la pantalla coincide con el servidor
- bloqueada por: nada
