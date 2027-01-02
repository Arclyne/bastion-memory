---
tipo: tarea
id: T-186j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-186j · Huecos 2: casos menores de límites en la partida
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/06-partida-limites.md`, H2, H3, H5, N1 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- el contador dice «1 muros» / «1 walls» (`MatchWallsFormat`; `Bastion.Client/Screens/Matches/MatchScreenText.cs:48-51`).
- el contador de abandonos solo se escribe y nada lo lee; el script cita CU-24 RN-05 y debería ser CU-17 RN-05 (`Bastion.Domain/Statistics/ModeStatistic.cs:35, 60-63`; `database/02_create_tables.sql:364`). Decidir si se usa para algo.
- los relojes de pantalla (propio y cuenta atrás del ausente) usan la hora del cliente al recibir el aviso y pueden mostrar «0:01» ya agotado (`MatchPlayViewModel.cs:183-204, 412-419`; `Connection/MatchConnectionViewModel.cs:254-259, 447`).
- una jugada aceptada con la ausencia vencida deja la hora de fin antes de esa jugada (`Bastion.Domain/Matches/Match.cs:652-657`); se arregla con [[T-174j-huecos-2-revisar-reloj-y-ausencia|T-174j]].
- más plurales fijos (segunda revisión, caso 37, confirmados por Fable): «1 de 1 conectados» en el chat, común con poca gente (`LobbyChatViewModel.cs:213`); «1 muros» en el modo de sala (`RoomModeOptionViewModel.cs:52`); «Cuenta bloqueada por 1 minutos» y su par del segundo factor, muy raro (`LoginViewModel.cs:390`, `LoginCodeViewModel.cs:204`); «1 jugadas» (`Closure/MatchEndText.cs:134-143`).
- avance (2027-01-01, visto en el juego): en la rama local `match-board-input` de Jose, sin subir, el contador de la partida dice «1 muro» ([[D-388j-mover-con-la-sesion-terminada-lleva|D-388j]]). Falta «1 muros» en el modo de la sala y lo demás.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
