---
tipo: tarea
id: T-231j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-231j · Huecos 2: dar salida al aviso de conexión perdida del menú
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/32-transversal-reinicio.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, común (en cada reinicio o caída del servidor)
- qué pasa: en el menú, al perderse el canal aparece un velo a pantalla completa con «Conexión perdida» / «Reconectando...», sin botones. Reintenta a los 2, 5, 10, 20 y 30 s y luego cada 30 s sin tope, sin mostrar nunca un error. La única salida es cerrar la ventana: no puede cerrar sesión ni volver al inicio. [[D-093a-la-reconexion-se-arma-con-la|D-093a]] decía «error tras 3 intentos».
- propuesta (Claude eligió, sin aprobar): tras unos intentos, mostrar «No pudimos reconectar.» con «Reintentar» y «Cerrar sesión», y que el velo diga cuándo es el próximo intento.
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/MainMenuView.cs:923, 961-971`; `Controls/ModalLayer.cs:14-19`; `MainMenuViewModel.cs:28, 177-188, 211-218`.
- relacionado: [[T-152j-huecos-dar-salida-a-volviendo-a|T-152j]] y [[T-185j-huecos-2-reintentar-la-vuelta-antes|T-185j]] (velos de la partida).
- avance (2026-12-30, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#122, sin fusionar; borrar esta tarea cuando se fusione.
- hecho cuando: el jugador con el servidor caído puede salir del menú o cerrar sesión sin cerrar el juego
- bloqueada por: nada
