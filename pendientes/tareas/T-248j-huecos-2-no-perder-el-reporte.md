---
tipo: tarea
id: T-248j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-248j · Huecos 2: no perder el reporte a medias al cambiar de pantalla
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/41-social-concurrencia.md`, H3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable (la partida puede terminar en cualquier momento por abandono del rival)
- qué pasa: si la partida termina mientras el jugador escribe un reporte, el diálogo de fin se coloca encima con su capa a pantalla completa; sus botones cambian de pantalla y el cambio vacía los diálogos, así que el texto del reporte se pierde sin aviso. Desde la sala pasa igual cuando empieza la partida. CU-27 EX-03 pide conservar lo capturado (lo dice para la conexión perdida; este caso no lo contempla). Agrava [[T-164j-huecos-dejar-reportar-despues-de-terminar|T-164j]]: después ya no se puede reportar con la partida adjunta.
- propuesta (Claude eligió, sin aprobar): no abrir el diálogo de fin encima de un reporte abierto hasta que el jugador lo envíe o lo cancele, y lo mismo al empezar la partida desde la sala; o conservar el reporte a medias y su partida para enviarlo después.
- código (desde `bastion/src/`): `Bastion.Client/Platform/ScreenHost.cs:50-51, 65-75`; `Bastion.Client/Controls/ModalLayer.cs:16-18`; `Bastion.Client/Screens/Matches/MatchView.cs:75-80`; `Screens/Matches/Closure/MatchEndDialogView.cs:169-188`; `Bastion.Client/Screens/Navigator.cs:396, 406-415`.
- hecho cuando: un reporte a medias no se pierde sin que el jugador lo decida
- bloqueada por: nada
