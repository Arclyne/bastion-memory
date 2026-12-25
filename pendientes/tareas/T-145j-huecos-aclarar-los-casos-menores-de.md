---
tipo: tarea
id: T-145j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-145j · Huecos: aclarar los casos menores de la partida
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 6); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- confirmar el abandono justo cuando la partida termina lleva al menú sin mostrar el resultado; CU-16 FA-04 pide la pantalla de fin.
- unas tablas que ya caducaron desaparecen al pulsar «Aceptar» sin decir que ya no había oferta.
- «Ofrecer tablas · en N jugadas» cuenta una de más si se ofrece en el propio turno, se juega y luego la oferta se rechaza o caduca.
- código (desde `bastion/src/`): `Bastion.Server.Application/Matches/Abandonment/MatchAbandonmentService.cs:100-109`; `Bastion.Client/Screens/Matches/Draws/MatchDrawViewModel.cs:288-292, 368-372, 416-422`; `Bastion.Domain/Matches/Match.cs:281-283, 308-310`.
- corrección (segunda revisión, caso 02, confirmada por Fable): «Rechazar» una oferta caducada se comporta igual que «Aceptar» (`MatchDrawViewModel.cs:275-297`). Al aceptar sube a media, poco probable: el jugador cree que pactó tablas y la partida sigue; CU-15 FA-07 pide la pantalla de fin si la partida terminó.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
