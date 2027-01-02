---
tipo: tarea
id: T-132j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-132j · Huecos: reconectar el menú cuando el canal cae en la pantalla de fin
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 4); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: si el canal se cae en la pantalla de fin de partida, el menú ya no se reconecta: no aparece la insignia de desconectado y cada búsqueda responde «Espera un momento y vuelve a intentarlo.» sin fin.
- propuesta (Claude eligió, sin aprobar): que el menú retome la reconexión al volver de la partida.
- código (desde `bastion/src/`): `Bastion.Client.Networking/Notifications/NotificationClient.cs:304-312`; `Bastion.Client/Screens/Matches/Connection/MatchConnectionViewModel.cs:416`; `Bastion.Client/Screens/Navigator.cs:438-446`.
- avance (2027-01-02, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#122, sin fusionar: al abrir, el menú revisa la conexión y la recupera ([[D-350j-el-menu-deja-salir-y-volver|D-350j]]). Hay una prueba que lo cuida. Borrar esta tarea cuando se fusione.
- hecho cuando: el menú se reconecta después de una caída en la pantalla de fin
- bloqueada por: nada
