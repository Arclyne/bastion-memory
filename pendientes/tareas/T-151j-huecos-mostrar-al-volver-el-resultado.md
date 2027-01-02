---
tipo: tarea
id: T-151j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-151j · Huecos: mostrar al volver el resultado de la partida decidida
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: si la partida se decidió con el juego cerrado (regla de ausencia, abandono del rival, reloj), al volver a entrar no se le dice nada; el menú solo busca partidas sin terminar. También le pasa a quien salió por desconexión de una partida de cuatro. CU-19 FA-03 y POST-04 prometen el resultado.
- propuesta (Claude eligió, sin aprobar): «Tu partida contra {rival} terminó mientras no estabas: {resultado}. Está en tu historial.»
- código (desde `bastion/src/`): `Bastion.Server.Application/Matches/Connection/MatchConnectionService.cs:63-82`; `Bastion.Client/Screens/MainMenu/MainMenuViewModel.cs:131-150`; `Bastion.Server.Adapters/Persistence/Repositories/MatchRepository.cs:378-391`.
- relacionado: D-093a (Claude eligió no mostrarlo; nadie lo aprobó).
- avance (2027-01-02, visto en el juego): resuelta en el PR Arclyne/bastion#133, abierto y sin fusionar ([[D-403j-al-abrir-el-menu-se-ve|D-403j]]). Borrar esta tarea cuando se fusione.
- hecho cuando: al volver, el jugador ve el resultado que no vio
- bloqueada por: nada
