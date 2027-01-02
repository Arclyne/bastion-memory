---
tipo: tarea
id: T-113j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-113j · Huecos: reintentar la vuelta a la partida en curso
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, problema común 4); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta
- qué pasa: la consulta de «partida en curso» solo se hace al entrar al menú después de iniciar sesión. Si falla una vez, queda en la bitácora y el jugador ve el menú normal; no se repite al reconectar ni al volver de otra pantalla. «Ya tienes una partida en curso.» y «Tienes una partida en curso.» no traen botón, y la partida sigue sin él hasta perderla con elo.
- también: si el cliente se reconecta justo al crearse la partida, antes de que el servidor note la caída, el servidor lo cuenta como conectado; el aviso de partida encontrada se perdió y no aplica la regla de desconexión.
- propuesta (Claude eligió, sin aprobar): reintentar la consulta con las mismas esperas que el resto, repetirla al reconectar en el menú y que esos rechazos ofrezcan «Volver a la partida» (lo pide CU-09).
- código (desde `bastion/src/`): `Bastion.Client/Screens/Navigator.cs:114-121`; `Bastion.Client/Screens/MainMenu/MainMenuViewModel.cs:102-110, 131-137, 220-254`.
- otro caso (segunda revisión, caso 13, confirmado por Fable): si el servidor cae entre guardar una partida y avisarla, tras el reinicio nadie la ve; con cuatro jugadores el reloj los saca uno a uno con elo (lo que decide D-289j), con dos sale tablas sin elo. CU-09 EX-05 pide ofrecer volver.
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: la consulta al entrar se repite hasta tener respuesta; hay tarjeta y aviso para volver a la partida. Falta: la tarjeta no sale si el menú ya estaba abierto, y crear sala o unirse con código no ofrecen volver.
- hecho cuando: un jugador con partida en curso siempre encuentra cómo volver; probado cortando la red al entrar
- bloqueada por: nada
