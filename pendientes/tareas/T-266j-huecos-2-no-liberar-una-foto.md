---
tipo: tarea
id: T-266j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-266j · Huecos 2: no liberar una foto que sigue en pantalla
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/48-perfil-limites.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, muy raro (el juego se cierra)
- qué pasa: la caché de texturas de fotos guarda 64 y libera la menos usada sin saber si sigue en pantalla; el orden de uso solo se renueva cuando una vista recibe la foto, no al dibujarla. Tras ver 64 fotos distintas seguidas (búsquedas del ranking, tarjetas de perfil o fotos soltadas en el editor sin guardar) puede liberarse la foto propia del menú o la de un asiento de la sala, y al dibujarla Gum falla («Texture is disposed.»); nada atrapa el fallo y el juego se cierra. El ranking normal no llega porque cada página vuelve a pedir la foto propia. Falta confirmar que Gum siempre lance.
- propuesta (Claude eligió, sin aprobar): que la caché no libere una textura en uso (contar usos o renovar al dibujar), o que la vista vuelva a pedir la foto si la encuentra liberada.
- código (desde `bastion/src/Bastion.Client/`): `Theme/RecentPhotoCache.cs:48-62`; `Theme/AvatarTextures.cs:18`; `Controls/AvatarView.cs:72-80`; `BastionGame.cs:104-112`; `Screens/MainMenu/Leaderboard/LeaderboardViewModel.cs:306, 420`.
- prueba en el juego propuesta (sin correr, pide el OK de José): con datos de prueba de más de 64 cuentas con foto, buscar en el ranking hasta ver 64 fotos distintas y volver al menú.
- hecho cuando: ninguna foto en pantalla se libera, sin importar cuántas se vean
- bloqueada por: nada
