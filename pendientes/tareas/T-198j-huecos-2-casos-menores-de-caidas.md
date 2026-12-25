---
tipo: tarea
id: T-198j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-198j · Huecos 2: casos menores de caídas en salas
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/13-busqueda-salas-caidas.md`, H5 y H6a); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- el cierre de las salas que quedaron abiertas se intenta una sola vez al arrancar y solo queda en la bitácora; la fila queda abierta y aparta su código (sin efecto real con 32^6 códigos). Lo mismo si falla el cierre al salir el último (`Bastion.Server.Host/Rooms/RoomCleanupService.cs:49-60`; `RoomKeeper.cs:146`).
- tras un reinicio, «Aceptar» un reto viejo da «No se pudo responder el reto. Intenta de nuevo.» o «Espera un momento y vuelve a intentarlo.» en vez de «El reto ya no está disponible.», hasta que el canal se reconecta (`Bastion.Client/Screens/MainMenu/Rooms/Invitations/RoomInvitationViewModel.cs:51-52, 203-207`).
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
