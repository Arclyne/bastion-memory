---
tipo: tarea
id: T-244j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-244j · Huecos 2: casos menores de la reconexión del menú
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/33-transversal-reconexion-menu.md`, H5 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- el ranking lee las fotos de perfil una por una mientras se marca ocupado, con las pestañas apagadas; en el peor caso (11 fotos que no responden) unos 110 s, sin medir (`Bastion.Client/Screens/MainMenu/Leaderboard/LeaderboardViewModel.cs:294-307, 336-386`; `Profile/ProfilePhotoCache.cs:44-71`).
- un reintento ya encolado corre después de cerrar el menú; si falla, deja un menú muerto sin reintentar (`MainMenuViewModel.cs:195-198`); variante de [[T-149j-huecos-no-abrir-la-partida-sin|T-149j]].
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, sin fusionar: un reintento ya no corre después de cerrar el menú. Falta: las fotos del ranking.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
