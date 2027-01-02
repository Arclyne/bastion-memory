---
tipo: tarea
id: T-221j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-221j · Huecos 2: casos menores de salidas en salas
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/18-busqueda-salas-salidas.md`, H2, H4, H5 y el hallazgo nuevo de Fable); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja (media si estaba enviando algo)
- al llegar una partida, la pantalla se cambia sin preguntar: el perfil sin guardar se pierde sin «¿Descartar los cambios?», el segundo factor se abandona en silencio y el reporte se cierra; si estaba enviando, no sabe si se guardó (`Bastion.Client/Screens/Navigator.cs:198-217, 406-415`; `Platform/ScreenHost.cs:38-53`; `Settings/ProfileEditViewModel.cs:285-299`).
- un reto que llega con un diálogo abierto queda bajo el velo de la capa modal; con Escape se puede contestar. Falta verlo en el juego (`MainMenuView.cs:924, 973-979`; `ScreenHost.cs:65-75`).
- Ajustes (920×600) se dibuja encima de la sala y tapa «Todos listos.» e «Iniciar partida». Falta ver en el juego la altura y la opacidad (`Settings/SettingsPanel.cs:16-18, 67-68`; `Rooms/PrivateRoomPanel.cs:15-16`).
- si «Cerrar sesión» falla por red, el cliente olvida la sesión y el servidor la conserva con su búsqueda y sala hasta que el canal se cierre (`SettingsViewModel.cs:200-211`); misma raíz que [[T-212j-huecos-2-recuperar-la-busqueda-y|T-212j]] y «notar a tiempo la caída de red en partida» (resuelta en el PR #133).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
