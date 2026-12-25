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
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
