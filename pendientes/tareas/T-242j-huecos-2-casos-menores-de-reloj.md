---
tipo: tarea
id: T-242j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-242j · Huecos 2: casos menores de reloj y tiempos
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/35-transversal-reloj.md`, H2 a H5 y N3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- con el reloj del equipo muy desfasado o la zona mal puesta, el fin del silencio y de la suspensión y «Hoy»/«Ayer» del chat engañan (`Bastion.Client/Screens/MainMenu/Chat/ChatRejectionText.cs:48-49`; `Screens/Login/LoginViewModel.cs:282-283`; `Chat/ChatTimeText.cs:29-58`).
- «Visto hace un momento» se calcula una vez y no se refresca con el menú abierto; la fila de conversación no pasa a «Ayer» tras la medianoche (`Friends/Roster/LastSeenText.cs:13-37`; `ConversationRowViewModel.cs:59`).
- si el jugador atrasa la hora de su equipo, la cola muestra «En la cola · -01:-20» (`MatchSearchViewModel.cs:405, 416-421`).
- las sesiones vencidas nunca se cierran en la base ni dejan `SESION_EXPIRADA` (CU-01 RN-17); después se cierran con motivo `CredentialsChanged` o `Sanction` y una hora posterior al vencimiento (`SessionRepository.cs:36-42`; `PasswordChangeService.cs:144, 163`; `PlayerReportService.cs:226, 229`).
- nota de diseño: las columnas tienen `DEFAULT (SYSUTCDATETIME())` y la aplicación usa su propia hora; con SQL Server en otra máquina habría dos relojes (no comprobado si EF envía siempre el valor).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: las sesiones vencidas se cierran y se anotan. Falta: lo demás del reloj desfasado.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
