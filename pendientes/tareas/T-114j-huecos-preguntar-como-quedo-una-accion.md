---
tipo: tarea
id: T-114j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-114j · Huecos: preguntar cómo quedó una acción tras un tiempo agotado
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, problema común 5); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media a alta
- qué pasa: una llamada que tarda más de 20 s se trata como conexión perdida aunque el servidor la haya hecho, y el cliente casi nunca pregunta después. Casos sin tarea propia: iniciar la búsqueda («Se perdió la conexión.», pudo quedar en la cola), chat («Tu mensaje no se envió.», los demás ya lo leyeron), solicitud de amistad («No se pudo enviar la solicitud.», ya se guardó) y aceptar una solicitud (luego «Esta solicitud ya no está disponible.»).
- propuesta (Claude eligió, sin aprobar): después del tiempo agotado, preguntar al servidor y mostrar el estado real; si no se puede, depende de la pregunta.
- código (desde `bastion/src/`): `Bastion.Client.Networking/Channels/ServiceFailureTranslator.cs:19`; `Bastion.Client.Networking/Channels/ChannelLifecycle.cs:14`.
- relacionado: D-296j, T-98j; los casos con tarea propia son «confirmar el estado del segundo factor tras una respuesta perdida» (resuelta en el PR #126), [[T-127j-huecos-avisar-bien-cuando-el-idioma|T-127j]], «cancelar la búsqueda solo cuando el servidor confirma» (resuelta en el PR #129), «preguntar por la sala tras un tiempo agotado» (resuelta en el PR #130), [[T-144j-huecos-no-decir-que-la-jugada|T-144j]] y [[T-165j-huecos-no-perder-el-reporte-con|T-165j]].
- otro caso (segunda revisión, caso 04, confirmado por Fable): ofrecer tablas guarda la oferta y avisa al rival antes de responder; si la respuesta se pierde, sale «No pudimos enviar la oferta de tablas.» y el rival puede aceptarla (`Bastion.Server.Application/Matches/Draws/MatchDrawService.cs:64-68`; `Bastion.Client/Screens/Matches/Draws/MatchDrawViewModel.cs:164-171`).
- más (segunda revisión, caso 39, confirmado por Fable, media, poco probable): responder o eliminar con la respuesta perdida da «No se pudo responder la solicitud.» o «No se pudo eliminar.»; el reintento quita la fila sin recargar amigos (el amigo nuevo no aparece) o cierra en silencio (`FriendRequestsViewModel.cs:346-390`; `FriendActionsViewModel.cs:221-230`). En el chat de partida, toda falla de red da «El chat de la partida no está disponible en este momento.» aunque el rival ya lo leyó (`MatchChatViewModel.cs:97-108, 157-161`); CU-20, CU-22 y CU-24 EX-02 piden decir «no confirmado» y recargar.
- avance (2027-01-02, visto en el juego): el caso de las tablas está resuelto en el PR Arclyne/bastion#132, fusionado el 2027-01-02 ([[D-394j-el-final-de-una-partida-siempre|D-394j]]). Faltan los sociales.
- hecho cuando: ningún tiempo agotado se muestra como un fallo seguro
- bloqueada por: [[Q-27j-huecos-reabrir-los-mensajes-genericos-para|Q-27j]]
