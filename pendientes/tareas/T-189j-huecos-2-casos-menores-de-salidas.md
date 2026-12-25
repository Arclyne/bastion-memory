---
tipo: tarea
id: T-189j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-189j · Huecos 2: casos menores de salidas en la partida
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/09-partida-salidas.md`, H1, H2, H4, H5, N1 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- la confirmación de abandono no recuerda que hay una oferta de tablas del rival que se podría aceptar (`Bastion.Client/Screens/Matches/Abandonment/AbandonConfirmDialogView.cs:31-55`).
- cerrar la ventana descarta un reporte a medias, incluso en «Enviando...», sin preguntar (`Screens/Navigator.cs:154-161`; `Screens/Reports/ReportDialogViewModel.cs:210-218, 242`); pariente de [[T-165j-huecos-no-perder-el-reporte-con|T-165j]].
- tras confirmar el cierre con el servidor lento, el juego tarda hasta 30 s en cerrarse con el tablero normal y sin «Cerrando...» (`MatchAbandonmentViewModel.cs:129-132, 153-158`; `BastionGame.cs:119-123`).
- los avisos de tablas duran 3 s y se borran aunque estén bajo un diálogo; «No pudimos enviar la oferta de tablas.» queda bajo «Reconectando...» (`Draws/MatchDrawViewModel.cs:23, 257-273, 466-469`).
- no hay manejo de minimizar o perder el foco; falta una prueba en vivo para ver si DesktopGL sigue ejecutando `Update` minimizado.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
