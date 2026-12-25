---
tipo: tarea
id: T-263j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-263j · Huecos 2: casos menores de red en el perfil y las consultas
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/47-perfil-red-repeticiones.md`, H2 a H7 y N1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja (baja-media el editor que no se cierra)
- el error de una acción sobre A sale en la tarjeta de B y «Añadir amigo» o «Aceptar» quedan apagados en B hasta 20 s (`Profile/PlayerCardActionsViewModel.cs:81, 88, 183, 188-197, 217-225`).
- una foto de A que falla tarde borra la de B; en el avatar propio, dos cargas cruzadas pueden dejar la foto anterior (`Profile/PlayerCardViewModel.cs:375, 398-402`; `Profile/OwnAvatarViewModel.cs:53-66`).
- si falla un cambio de página, pestaña o filtro, la página anterior sigue en pantalla con «No se pudo cargar el ranking.» o «No pudimos cargar tu historial.»; «Reintentar» pide lo que falló y sigue activo mientras reintenta, sin texto de carga; si falló la primera carga, no se recarga sola al reconectar (`Leaderboard/LeaderboardViewModel.cs:250-253, 296, 405-410`; `History/MatchHistoryViewModel.cs:210-213, 233, 349-355`; `Screens/ViewFactory.cs:222-224`). CU-25 EX-02 pide esqueleto con «Reintentar».
- el editor de perfil no se puede cerrar mientras carga (unos 40 s en el peor caso) y el botón dice «Guardando...» mientras carga (`Settings/ProfileEditViewModel.cs:107-116, 146-153, 287-290, 313-316`).
- dos guardados de foto cruzados en el servidor dejan un archivo huérfano; sin efecto visible (`Bastion.Server.Application/Profiles/ProfilePhotoService.cs:44-51, 127-145`).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
