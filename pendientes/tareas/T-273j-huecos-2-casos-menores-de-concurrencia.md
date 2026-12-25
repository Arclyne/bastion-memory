---
tipo: tarea
id: T-273j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-273j · Huecos 2: casos menores de concurrencia y salidas en el perfil
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/50-perfil-concurrencia-estado-salidas.md`, H2, H3 y H4); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja (baja-media el primero)
- cuando el servidor rechaza una acción de amistad desde la tarjeta de otro jugador, la tarjeta solo muestra el error y no corrige el botón, ni escucha avisos de amistad: «Aceptar» se queda con «Esta solicitud ya no está disponible.» y «Añadir amigo» con «Ya es tu amigo» (lo de «Ya le enviaste una solicitud.» está en [[T-252j-huecos-2-casos-menores-de-repeticiones|T-252j]]; lo del panel, en [[T-236j-huecos-2-actualizar-solicitudes-y-amigos|T-236j]]) (`Screens/MainMenu/Profile/PlayerCardActionsViewModel.cs:81, 88, 193-197`; `Profile/PlayerCardViewModel.cs:204-231, 271-286`).
- si la pantalla cambia con el editor de perfil abierto (llega una partida, vence la sesión, o se cierra sesión mientras guarda), el editor sigue escuchando los archivos soltados todo el juego y cada imagen soltada se decodifica otra vez, una vez por editor huérfano (`Settings/SettingsViewModel.cs:265-273`; `Screens/Navigator.cs:198-217`; `Platform/WindowPhotoDropSource.cs:19, 29-37`; `Settings/ProfileEditViewModel.cs:311-319, 474-477`).
- el historial pagina por posición: si entra una partida arriba mientras se hojea (un cierre reintentado), la página siguiente repite una fila (`Bastion.Server.Application/PlayedMatches/PlayedMatchService.cs:50-55`; `PlayedMatchRepository.cs:38-42`).
- rutas del cliente desde `bastion/src/Bastion.Client/`.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
