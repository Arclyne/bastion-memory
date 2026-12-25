---
tipo: tarea
id: T-214j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-214j · Huecos 2: decirle al invitado qué opciones piden cuenta
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/17-busqueda-salas-invitado.md`, H1 y H2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, común
- qué pasa: el menú del invitado solo muestra «Partida privada» y «Unirse con código»; «Crear sala» y «Buscar partida» no aparecen y ningún texto dice que piden cuenta, ni siquiera el aviso al entrar como invitado. Dos invitados no pueden jugar entre sí sin un registrado que cree la sala.
- qué piden los casos de uso: CU-09 FA-08 paso 1 (indicar que la clasificatoria pide cuenta); CU-10, CU-12 y CU-03 RN-05 (el invitado crea salas), contra D-131j y D-136j.
- propuesta: según [[Q-40j-huecos-2-si-el-invitado-puede|Q-40j]].
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/MainMenuView.cs:370-382, 512-560`; `Screens/Login/LoginView.cs:284-300`; `MatchEndViewModel.cs:35`; `Bastion.Server.Application/Rooms/PrivateRoomService.cs:39`; `Matchmaking/Search/MatchmakingPlayerVerifier.cs:38`.
- relacionado: [[T-52j-corregir-cu-03-en-los-requisitos|T-52j]] (corregir CU-03; falta nombrar CU-10 y CU-12).
- más (segunda revisión, caso 25, confirmado por Fable, baja): el único camino del invitado a «Crear cuenta» es «Salir» y luego el inicio de sesión, y nada lo dice; lo jugado como invitado no pasa a la cuenta nueva (`MainMenuView.cs:414-433`; `LoginView.cs:251-256`).
- también (segunda revisión, caso 45, confirmado por Fable, baja, común): CU-21 FA-01 y CU-08 FA-06 piden avisar al invitado que amigos y perfiles requieren cuenta; hoy esas opciones solo están ocultas y «Esta opción es solo para cuentas registradas.» solo sale si el servidor rechaza (`MainMenuView.cs:127-134, 370-383, 476-485`).
- hecho cuando: el invitado sabe qué puede hacer y qué pide cuenta, y requisitos y código dicen lo mismo
- bloqueada por: Q-40j
