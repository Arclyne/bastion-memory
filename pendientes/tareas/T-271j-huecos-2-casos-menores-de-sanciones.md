---
tipo: tarea
id: T-271j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-271j · Huecos 2: casos menores de sanciones en el perfil
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/49-perfil-sanciones-tipo.md`, H3, N1 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- la tarjeta propia dice «Es la misma tarjeta que abren los demás desde el ranking, amigos o el fin de partida.», y el fin de partida no abre ninguna tarjeta ([[T-61a-abrir-la-tarjeta-de-otro-jugador|T-61a]] cubre construirlo, no el texto) (`Screens/MainMenu/Profile/PlayerCardView.cs:264-281`; `MainMenuView.cs:804-820`).
- «Los invitados no tienen estadísticas ni enlaces. Crea una cuenta para guardarlos.» hoy nadie lo ve; cuando se pueda abrir la tarjeta de un invitado lo leerá un jugador registrado, a quien no le toca crear cuenta (`PlayerCardView.cs:82`; `PlayerCardViewModel.cs:180-182`).
- al recargar una tarjeta ya cargada, si el jugador fue sancionado entretanto, sale «Este jugador ya no está disponible.» encima de los datos y botones viejos (`PlayerCardViewModel.cs:223-231, 288-311`).
- rutas desde `bastion/src/Bastion.Client/Screens/MainMenu/` salvo la primera.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
