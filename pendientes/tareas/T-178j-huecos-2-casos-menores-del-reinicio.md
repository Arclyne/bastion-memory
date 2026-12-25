---
tipo: tarea
id: T-178j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-178j · Huecos 2: casos menores del reinicio en la partida
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/04-partida-caidas.md`, H2 y H5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- al volver a una partida ya terminada, el tablero de detrás del resumen queda sin peones (`Bastion.Client/Screens/Matches/MatchPlayViewModel.cs:262, 316-319`; `Bastion.Server.Host/Matches/MatchSnapshotTranslator.cs:82`).
- en cuatro, el resumen al volver nombra al ganador o al primero con ese motivo, no a quien cerró la partida (`Bastion.Server.Application/Matches/Connection/MatchConnectionService.cs:196-207`; `Closure/MatchEndViewModel.cs:163, 175`).
- tras un reinicio, un reloj que llegó a cero menos de un segundo antes de la caída vuelve a tener tiempo, porque la recuperación perdona todo lo gastado del turno (`Bastion.Domain/Matches/Match.cs:231-234, 382-383`; la prueba `TestMatchConnectionService.cs:235-254` lo fija). Qué se perdona lo decide [[Q-36j-huecos-2-que-tiempo-se-perdona|Q-36j]].
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: Q-36j (solo el reloj)
