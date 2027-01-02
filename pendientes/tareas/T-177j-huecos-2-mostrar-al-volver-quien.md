---
tipo: tarea
id: T-177j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-177j · Huecos 2: mostrar al volver quién ya terminó en partidas de cuatro
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/04-partida-caidas.md`, H3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja a media, común en cuatro tras cualquier reconexión
- qué pasa: las etiquetas «En la meta», «Sin reloj» y «Salió» solo salen del aviso en vivo. Al volver a la partida se crean modelos nuevos con la lista vacía, y el contrato trae `HasEnded` sin el motivo, así que el cliente no puede saber cuál poner. El peón de quien ya terminó desaparece sin aviso.
- propuesta (Claude eligió, sin aprobar): que el estado de la partida traiga el motivo de salida de cada jugador y que la pantalla lo use al volver.
- código (desde `bastion/src/`): `Bastion.Client/Screens/Matches/MatchViewModel.cs:51-57, 138-142`; `Screens/Navigator.cs:359-374`; `Bastion.Server.Host/Matches/MatchSnapshotTranslator.cs:74-85`; `Screens/Matches/MatchPlayViewModel.cs:316`.
- relacionado: [[T-169j-huecos-2-no-pisar-jugadas-nuevas|T-169j]] (el mismo método de volver).
- avance (2027-01-02, visto en el juego): resuelta en el PR Arclyne/bastion#133, abierto y sin fusionar ([[D-403j-al-abrir-el-menu-se-ve|D-403j]]). Borrar esta tarea cuando se fusione.
- hecho cuando: al volver a una partida de cuatro se ve quién salió y por qué
- bloqueada por: nada
