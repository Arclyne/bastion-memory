---
tipo: tarea
id: T-185j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-185j · Huecos 2: reintentar la vuelta antes de que venzan los 60 s
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/06-partida-limites.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, común en cortes de 40 a 60 s
- qué pasa: al caerse la conexión, el cliente reintenta a los 2, 7, 17, 37 y 67 s (o 2, 17, 37 y 67 s si cada intento agota sus 10 s), y el servidor decide la ausencia a los 60 s. Una red que vuelve entre unos 40 y 60 s llega con la partida ya decidida, sin elo. `ReconnectNow` existe pero solo lo usan las pruebas, la capa no tiene botones y nada dice el plazo de 60 s.
- qué pide el caso de uso: CU-19 EX-01 y EX-02 (reintento con espera creciente, sin tope); CU-19 y CU-17 siguen escritos para «Reclamar victoria», que ya no existe (avisar a quien lleva los requisitos).
- propuesta (Claude eligió, sin aprobar): reintentar cada pocos segundos mientras corran los 60 s y decir en la capa cuánto queda.
- código (desde `bastion/src/`): `Bastion.Client/Screens/Matches/Connection/MatchConnectionViewModel.cs:31, 202, 380-397`; `Bastion.Client.Networking/Channels/ChannelLifecycle.cs:12`; `Connection/LostConnectionOverlay.cs:20-25`.
- relacionado: [[T-152j-huecos-dar-salida-a-volviendo-a|T-152j]], [[T-146j-huecos-notar-a-tiempo-la-caida|T-146j]].
- avance (2027-01-02, visto en el juego): resuelta en el PR Arclyne/bastion#133, abierto y sin fusionar ([[D-399j-el-juego-vuelve-solo-a-la|D-399j]]). Borrar esta tarea cuando se fusione.
- hecho cuando: quien recupera la red dentro de los 60 s vuelve a su partida
- bloqueada por: nada
