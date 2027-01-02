---
tipo: tarea
id: T-138j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-138j · Huecos: aclarar los casos menores de las salas
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- un jugador puede quedar «listo» con ajustes que cambiaron en ese mismo instante.
- una sala sin actividad nunca se cierra; CU-10 dice que se cierra a los 30 minutos.
- un invitado puede quedar de anfitrión aunque no puede crear salas.
- el retado que prueba el código en una sala de dos lee «Revisa el código», porque su propia invitación ocupa la plaza.
- relacionado: el cambio de anfitrión en silencio ya está decidido (D-153a, T-68a).
- más (segunda revisión, casos 16 y 17, confirmado por Fable, baja): el invitado que hereda la sala puede cambiar ajustes, expulsar, iniciar y cerrar, porque solo se pide ser anfitrión; D-131j («nunca es anfitrión») quedó vieja con D-153a. Si el anfitrión es invitado, nadie puede retar: el registrado lee «Solo el anfitrión puede retar amigos a esta sala.» y el invitado no puede retar (`WaitingRoom.cs:193-205`; `FriendInvitationService.cs:49`). Y «La sala se cerró. {0} salió de la sala.» ya no le llega a nadie, porque la sala solo se cierra con el anfitrión solo (`NotificationChannelRegistry.cs:333-341`; `PrivateRoomViewModel.cs:909-911`). Ver [[D-356j-el-invitado-sigue-sin-crear-salas|D-356j]].
- avance (2027-01-01): resuelto en parte en el PR Arclyne/bastion#130, fusionado el 2027-01-02. La sala sin actividad se cierra ([[D-386j-una-sala-sin-cambios-en-treinta|D-386j]]). Falta revisar los demás casos contra esa rama.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
