---
tipo: tarea
id: T-243j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-243j · Huecos 2: que una llamada fallida por la red dispare la reconexión
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/33-transversal-reconexion-menu.md`, H4); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media
- qué pasa: en el menú, los reintentos solo nacen de la caída del canal de avisos o de una suscripción fallida. Si el corte es silencioso, el canal tarda hasta 60 s más 20 s en notarlo; mientras tanto, cada llamada normal que falla por la red solo muestra el error de su panel («Se perdió la conexión.», «No se pudo…») y el jugador no sabe que todo el juego está sin conexión.
- propuesta (Claude eligió, sin aprobar): que una falla de red en cualquier llamada del menú avise al menú, que muestre el velo y empiece los reintentos de una vez.
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/MainMenuViewModel.cs:68, 159-175, 211-218`; `Bastion.Client.Networking/Notifications/NotificationClient.cs:304-312`; `Bastion.Client.Networking/Channels/ChannelLifecycle.cs:14`.
- relacionado: [[T-132j-huecos-reconectar-el-menu-cuando-el|T-132j]], [[T-149j-huecos-no-abrir-la-partida-sin|T-149j]], [[T-231j-huecos-2-dar-salida-al-aviso|T-231j]].
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, sin fusionar: una llamada sin servidor pone el menú a reconectar. Falta: la primera llamada tras un corte espera 20 segundos.
- hecho cuando: la primera llamada que falla por la red pone el menú en reconexión
- bloqueada por: nada
