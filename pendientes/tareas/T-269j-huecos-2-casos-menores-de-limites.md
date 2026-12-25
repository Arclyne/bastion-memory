---
tipo: tarea
id: T-269j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-269j · Huecos 2: casos menores de límites en el perfil y las consultas
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/48-perfil-limites.md`, H2, H4, H5, H8 y nuevo); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- la foto elegida se decodifica en el hilo del juego (congela una fracción de segundo); hay tope de 20 MB por archivo pero no de píxeles, y un PNG liso enorme agota la memoria sin que los `catch` lo cubran (`Platform/ProfilePhotoPreparer.cs:52, 61-80, 102-107`; `Screens/PreparedPhoto.cs:7`).
- cuatro enlaces con nombres largos no caben en la tarjeta de 504 px (`Profile/PlayerCardView.cs:22-27, 140-144, 157-187`). Prueba propuesta (sin correr, pide el OK de José): cuenta con cuatro enlaces de 24 caracteres o más, abrir su tarjeta desde otro cliente.
- la línea de rivales del historial pisa el elo en partidas de cuatro o con un apodo de 30 (`History/MatchHistoryRowView.cs:12-16, 41-43, 76-77`); falta verlo en el juego.
- el servidor solo revisa firma y encabezado del PNG, no que decodifique (`Bastion.Domain/Profiles/ProfilePhotoPolicy.cs:27-52`); la caché de bytes de fotos no tiene tope (`Profile/ProfilePhotoCache.cs:18`).
- rutas desde `bastion/src/Bastion.Client/` salvo las de Domain; las del perfil bajo `Screens/MainMenu/`.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
