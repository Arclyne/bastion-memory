---
tipo: tarea
id: T-173j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-173j · Huecos 2: casos menores de repeticiones en la partida
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/02-partida-repeticiones.md`, H2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media (reintento muy raro) y baja (aviso debajo, poco probable)
- reintentar un abandono que el servidor ya aplicó (la primera respuesta se perdió y no llegó el aviso de fin) muestra «Vas a perder elo.» y luego el menú sin resultado; CU-17 FA-04 pide el resultado real. Amplía «mostrar el resultado cuando la partida termina sin aviso» (resuelta en el PR #131) y [[T-155j-huecos-aclarar-los-casos-menores-de|T-155j]].
- «No se pudo cerrar la partida. Inténtalo de nuevo.» se queda en la pantalla debajo de la tablilla de fin, porque solo se borra al abrir o cancelar el diálogo de abandono.
- código (desde `bastion/src/`): `Bastion.Client/Screens/Matches/Abandonment/MatchAbandonmentViewModel.cs:134, 168, 262-265, 309-313, 321-325, 350-354`; `Screens/Matches/MatchView.cs:75-76, 186-198`; `Bastion.Server.Application/Matches/Abandonment/MatchAbandonmentService.cs:100-109`.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
