---
tipo: tarea
id: T-194j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-194j · Huecos 2: casos menores de concurrencia en salas
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/12-busqueda-salas-concurrencia.md`, H2, H5, H6 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- «Salir» justo después de que el anfitrión pulsó «Iniciar» devuelve al menú y luego mete al jugador en la partida sin texto (`Bastion.Client/Screens/MainMenu/Rooms/PrivateRoomViewModel.cs:532-535`; `Bastion.Server.Application/Rooms/RoomRegistry.cs:156-160`); misma raíz que «no arrancar la partida privada para quien salió» (resuelta en el PR #130).
- la base puede guardar ajustes de sala que en memoria se rechazan si alguien entra en ese instante; nadie más los lee (`RoomKeeper.cs:94-101`).
- «Cerrar sala» del anfitrión solo, justo cuando alguien entra, pasa la sala al recién llegado sin texto (D-153a); el aviso del reto conserva ajustes viejos (`Rooms/Invitations/RoomInvitationViewModel.cs:331-344`).
- aceptar un reto mientras se busca solo dice «Estás buscando partida. Cancela la búsqueda primero.»; CU-23 FA-09 pide ofrecer cancelar la búsqueda ahí mismo.
- avance (2027-01-01): resuelto en parte en el PR Arclyne/bastion#130, fusionado el 2027-01-02. Los ajustes ya no quedan distintos en la base y en la memoria ([[D-384j-un-jugador-esta-en-una-sala|D-384j]]). Falta lo demás.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
