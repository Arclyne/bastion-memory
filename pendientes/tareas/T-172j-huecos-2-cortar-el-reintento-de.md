---
tipo: tarea
id: T-172j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-172j · Huecos 2: cortar el reintento de volver a la partida al salir del menú
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/02-partida-repeticiones.md`, H3); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, muy raro
- qué pasa: el bucle que reintenta «volver a la partida» al iniciar sesión no se corta cuando el menú se cierra (por ejemplo, al cerrar sesión mientras la red falla). Si el jugador vuelve a entrar, el bucle viejo usa el token viejo: con el token ya inválido, cierra la sesión nueva con «Tu sesión terminó. Vuelve a iniciar sesión.»; con el token aún válido, abre la partida sobre la sesión nueva.
- propuesta (Claude eligió, sin aprobar): cancelar el reintento al cerrar el menú y que el navegador ignore eventos de una sesión que ya no es la actual.
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/MainMenuViewModel.cs:152-157, 264-278, 293-312`; `Screens/Navigator.cs:266-267, 310-321, 359-374`; `Screens/MainMenu/Settings/SettingsViewModel.cs:196-218`.
- relacionado: [[T-152j-huecos-dar-salida-a-volviendo-a|T-152j]] (el velo sin salida), [[T-113j-huecos-reintentar-la-vuelta-a-la|T-113j]].
- más llamadas en vuelo (segunda revisión, caso 33, confirmado por Fable, media-baja, muy raro): un `Subscribe` del menú que queda colgado con red lenta, si el jugador cierra sesión y vuelve a entrar, responde sesión inválida y cierra la sesión nueva con «Tu sesión terminó.» (`MainMenuViewModel.cs:111-116`; `Navigator.cs:267, 310-321`). El ranking, el historial y la tarjeta del jugador tampoco se sueltan al cambiar de pantalla y pueden hacer lo mismo (`Navigator.cs:246, 255, 257, 296-302`). Ignorar eventos de una sesión que no es la actual lo cubre todo.
- hecho cuando: un reintento de una sesión vieja no toca la sesión nueva
- bloqueada por: nada
