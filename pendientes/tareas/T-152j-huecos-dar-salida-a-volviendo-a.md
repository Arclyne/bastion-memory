---
tipo: tarea
id: T-152j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-152j · Huecos: dar salida a «Volviendo a tu partida»
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: si volver a la partida falla una y otra vez (cierre pendiente, base caída), se reintenta sin límite tras un velo sin botones que dice «Tu reloj sigue corriendo.», aunque la partida ya tenga resultado; dentro de la partida pasa lo mismo con «Reconectando...». CU-19 FA-01 pide «Volver a la partida» y «Más tarde», y EX-03 volver al menú con un error tras tres fallos.
- propuesta (Claude eligió, sin aprobar): «No pudimos volver a tu partida. Seguimos intentando.», con un botón «Ir al menú».
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/MainMenuViewModel.cs:264-313`; `Bastion.Client/Screens/MainMenu/ReturningToMatchOverlay.cs:16-31`; `Bastion.Client/Screens/Matches/Connection/MatchConnectionViewModel.cs:322-325, 380-397`.
- corrección (segunda revisión, caso 02, confirmada por Fable): los tres fallos que llevan al menú son de CU-19 EX-03 (estado malformado); EX-01 y EX-02 reintentan sin límite. Lo que sí falta es lo de FA-01: «Volver a la partida» y «Más tarde».
- otra causa (segunda revisión, caso 04): la capa «Reconectando...» reintenta igual una falla fija del servidor que una caída, sin tope; volver a unas tablas acordadas falla siempre y no se arregla esperando («volver a una partida que terminó en tablas acordadas» (resuelta en el PR #132)).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: «Volviendo a tu partida» y «Conexión perdida» del menú tienen «Cerrar sesión» ([[D-350j-el-menu-deja-salir-y-volver|D-350j]]). Falta: «Conexión perdida» dentro de la partida sigue sin botón y no hay «Más tarde».
- avance (2027-01-02, visto en el juego): «Conexión perdida» dentro de la partida ya dice la verdad y deja ir al menú después de un minuto, en el PR Arclyne/bastion#133, fusionado el 2027-01-02 ([[D-400j-conexion-perdida-dice-de-quien-es|D-400j]]). Falta «Más tarde», que CU-19 pide y el juego no tiene (T-279j).
- hecho cuando: el jugador puede salir del velo y sabe qué está pasando
- bloqueada por: nada
