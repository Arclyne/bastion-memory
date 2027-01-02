---
tipo: tarea
id: T-175j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-175j · Huecos 2: casos menores de concurrencia en la partida
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/03-partida-concurrencia.md`, H3, H4 y N1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- si los dos ofrecen tablas (o uno pulsa «ofrecer» con la oferta del rival abierta), la partida termina en tablas, pero «Ofreciste tablas» puede quedarse junto a su reloj después del fin; `CanOfferDraw` no mira si hay una oferta del rival (`Bastion.Client/Screens/Matches/Draws/MatchDrawViewModel.cs:107, 149-150, 448-458`; `Matches/MatchViewModel.cs:283-292`).
- la confirmación de abandono que no se refresca cuando sale otro jugador ni se cierra al terminar la partida (H4 y N1) pasó a «cerrar o refrescar la confirmación de abandono cuando cambia la partida» (resuelta en el PR #132), que junta los casos 03 y 05.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
