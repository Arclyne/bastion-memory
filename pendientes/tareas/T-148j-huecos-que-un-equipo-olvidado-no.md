---
tipo: tarea
id: T-148j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-148j · Huecos: que un equipo olvidado no se quede con la partida
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 7); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: a una laptop se le cae la red y se queda reintentando; el jugador sigue la partida desde otro equipo. Cuando vuelve la red, la laptop se suscribe otra vez (ignora «otro dispositivo» mientras reintenta) y le quita la partida al equipo donde sí se juega. Ahí sale «Sigues en otro dispositivo» con «Ir al menú», que no regresa a la partida; buscar partida dice «Ya tienes una partida en curso.» Solo la recupera cerrando sesión, y mientras tanto su reloj corre.
- propuesta (Claude eligió, sin aprobar): que un equipo que se está reconectando y recibe «otro dispositivo» deje de intentar; el diálogo, «Esta partida se abrió en otro dispositivo. Para seguirla aquí, cierra sesión y vuelve a entrar.» o un botón «Jugar aquí»; la búsqueda, «Tu partida sigue abierta en otro dispositivo.»
- código (desde `bastion/src/`): `Bastion.Client/Screens/Matches/Connection/MatchConnectionViewModel.cs:31, 386-397, 504`; `Bastion.Server.Host/Sessions/NotificationChannelRegistry.cs:87-115, 408-422`; `Bastion.Client/Screens/Navigator.cs:438-446`; `Bastion.Server.Application/Matchmaking/Search/MatchmakingPlayerVerifier.cs:49-52`.
- relacionado: D-093a.
- variante del menú (segunda revisión, caso 33, confirmado por Fable, alta por consecuencia, poco probable): iniciar sesión en otro equipo no cierra la sesión vieja y el servidor no cierra el canal reemplazado; si el canal del equipo viejo cae (suspensión, Wi-Fi), su menú reintenta solo y le quita la suscripción al equipo en uso, que no se entera: sigue en «Buscando partida» o, en partida, ve «Sigues en otro dispositivo» (`LoginService.cs:208-215`; `NotificationChannelRegistry.cs:87-115, 408-422`). Depende de Q-32j.
- hecho cuando: el equipo donde se juega conserva la partida o sabe cómo recuperarla
- bloqueada por: [[Q-32j-huecos-que-pasa-con-el-primer|Q-32j]]
