---
tipo: tarea
id: T-169j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-169j · Huecos 2: no pisar jugadas nuevas al volver a la partida
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/01-partida-red.md`, H5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta, muy raro (ventana de milisegundos a décimas de segundo)
- qué pasa: al volver a una partida, el cliente borra el tablero y copia turno y número de jugada de la respuesta sin compararlos con los avisos que ya llegaron. Si el aviso de la jugada del rival llega antes que la respuesta, queda pisado; desde el inicio de sesión, ese aviso se pierde porque aún no existe la pantalla de partida. En dos jugadores el cliente se queda en «Turno del rival», no puede mover y pierde por tiempo, con elo.
- qué pide el caso de uso: CU-19 POST-01 y RN-06 (el mismo estado que el servidor).
- propuesta (Claude eligió, sin aprobar): aplicar la respuesta de «volver» solo si su número de jugada no es menor que el que ya tiene la pantalla, o pedir el estado otra vez después de suscribirse.
- código (desde `bastion/src/`): `Bastion.Client/Screens/Matches/MatchPlayViewModel.cs:261-276, 395-400, 565`; `Matches/Connection/MatchConnectionViewModel.cs:300-301, 333-338, 351`; `Bastion.Client/Screens/Navigator.cs:119-120, 359-373`; `Bastion.Server.Application/Matches/Connection/MatchConnectionService.cs:85-113`.
- relacionado: [[T-149j-huecos-no-abrir-la-partida-sin|T-149j]] (la suscripción y el «volver» corren a la vez), [[T-113j-huecos-reintentar-la-vuelta-a-la|T-113j]].
- avance (2027-01-01, visto en el juego): resuelta en la rama local `match-state-refresh` de Jose, sin subir ([[D-389j-el-juego-pregunta-al-servidor-cuando|D-389j]]). Borrar esta tarea cuando se fusione.
- hecho cuando: volver a la partida nunca deja un turno o un tablero más viejo que el del servidor
- bloqueada por: nada
