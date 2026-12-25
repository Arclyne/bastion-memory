---
tipo: tarea
id: T-201j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-201j · Huecos 2: explicar el rechazo del certificado del servidor
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/19-cuenta-red.md`, H6, fuera del encargo); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable (solo al cambiar el certificado, pero afecta a todos los jugadores)
- qué pasa: el cliente lee la huella del certificado de la variable `BASTION_SERVER_THUMBPRINT`; si falta o no coincide, rechaza siempre la conexión y el jugador ve «Se perdió la conexión / Vuelve a intentarlo más tarde.». Solo la bitácora del cliente dice la causa. El remedio es cambiar la variable o el lanzador.
- sin comprobar: que WCF envuelva el rechazo en una `CommunicationException` (no se leyó).
- propuesta (Claude eligió, sin aprobar): un texto propio para el certificado no confiable que diga que hay que actualizar el lanzador o avisar al equipo.
- código (desde `bastion/src/`): `Bastion.Client.Networking/Channels/ServerAddress.cs:11, 22-26`; `ThumbprintX509CertificateValidator.cs:28-37`; `Channels/ServiceFailureTranslator.cs:19`.
- relacionado: [[T-22a-conectarse-al-host-por-nombre-de|T-22a]] (nombre del host).
- hecho cuando: un certificado que no coincide se distingue de una caída de red
- bloqueada por: nada
