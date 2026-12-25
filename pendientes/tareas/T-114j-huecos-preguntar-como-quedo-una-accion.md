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
- relacionado: D-296j, T-98j; los casos con tarea propia son [[T-123j-huecos-confirmar-el-estado-del-segundo|T-123j]], [[T-127j-huecos-avisar-bien-cuando-el-idioma|T-127j]], [[T-130j-huecos-cancelar-la-busqueda-solo-cuando|T-130j]], [[T-134j-huecos-preguntar-por-la-sala-tras|T-134j]], [[T-144j-huecos-no-decir-que-la-jugada|T-144j]] y [[T-165j-huecos-no-perder-el-reporte-con|T-165j]].
- hecho cuando: ningún tiempo agotado se muestra como un fallo seguro
- bloqueada por: [[Q-27j-huecos-reabrir-los-mensajes-genericos-para|Q-27j]]
