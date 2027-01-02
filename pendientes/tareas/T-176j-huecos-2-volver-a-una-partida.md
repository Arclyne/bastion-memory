---
tipo: tarea
id: T-176j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-176j · Huecos 2: volver a una partida que terminó en tablas acordadas
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/04-partida-caidas.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta, poco probable (quien ofreció pierde el canal un momento mientras el rival acepta; muy raro por reinicio del servidor)
- qué pasa: al volver a una partida que terminó en tablas acordadas, el servidor busca un participante con derrota o con forma de salida, no lo hay y lanza `InvalidOperationException`. El cliente lo recibe como error del servidor y reintenta sin fin bajo «Conexión perdida / Reconectando... / Tu reloj sigue corriendo.», sin botones. Si cierra la ventana lee «Cuenta como derrota y {0} gana la partida…» y «Vas a perder elo.», aunque en la base quedó un empate; al volver a entrar la partida ya no aparece y nunca ve el empate. Las tablas por desconexión sí funcionan.
- qué pide el caso de uso: CU-19 FA-03 y POST-04 (ver el resultado real).
- propuesta (Claude eligió, sin aprobar): que el resumen de una partida en tablas no busque un perdedor, y agregar la prueba de volver a unas tablas acordadas.
- código (desde `bastion/src/`): `Bastion.Server.Application/Matches/Connection/MatchConnectionService.cs:96-99, 194-207`; `Bastion.Domain/Matches/Match.cs:693-701`; `Participation.cs:105-113`; `Bastion.Client/Screens/Matches/Connection/MatchConnectionViewModel.cs:322-325, 393`; prueba `bastion/tests/Bastion.Server.Application.Tests/Matches/TestMatchConnectionService.cs:176-217`.
- relacionado: [[T-152j-huecos-dar-salida-a-volviendo-a|T-152j]] (la capa sin salida), [[T-151j-huecos-mostrar-al-volver-el-resultado|T-151j]].
- avance (2027-01-02, visto en el juego): resuelta en el PR Arclyne/bastion#132, abierto y sin fusionar ([[D-394j-el-final-de-una-partida-siempre|D-394j]]). Borrar esta tarea cuando se fusione.
- hecho cuando: volver a unas tablas acordadas muestra el empate; probado con dos clientes
- bloqueada por: nada
