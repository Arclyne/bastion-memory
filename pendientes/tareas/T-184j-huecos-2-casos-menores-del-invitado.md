---
tipo: tarea
id: T-184j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-184j · Huecos 2: casos menores del invitado
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/08-partida-invitado.md`, H3 y el nuevo de Fable); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- el botón «Salir» / «Exit» del invitado abre «¿Salir del juego?» / «Leave the game?» (`GuestExitTitle`), pero confirmar cierra la sesión y lleva al inicio de sesión, no cierra el juego. La consecuencia que avisa («Si sales, la cuenta de invitado se pierde.») sí es cierta (`Bastion.Client/Screens/MainMenu/MainMenuView.cs:370-382`; `Settings/SettingsViewModel.cs:183-219`; `Navigator.cs:323-333`).
- CU-26 RN-06 y CU-03 RN-05 dicen que el invitado consulta su historial de partidas de sala; el servidor se lo niega y el cliente muestra «Esta opción es solo para cuentas registradas.» (`Bastion.Server.Application/PlayedMatches/IPlayedMatchService.cs:23`; `MainMenu/History/MatchHistoryPanel.cs:72-76`). No hay decisión que lo acote: decidir si se construye o se corrige el requisito (puede ir con [[T-52j-corregir-cu-03-en-los-requisitos|T-52j]]).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#124, fusionado el 2027-01-02: el título ahora es «¿Salir de la cuenta de invitado?». Falta: el historial del invitado, que los casos de uso piden y el servidor niega.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
