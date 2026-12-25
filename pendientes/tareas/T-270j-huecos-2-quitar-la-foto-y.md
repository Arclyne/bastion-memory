---
tipo: tarea
id: T-270j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-270j · Huecos 2: quitar la foto y los enlaces que motivaron una sanción
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/49-perfil-sanciones-tipo.md`, H1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, común si alguien reporta un perfil ofensivo
- qué pasa: al reportar, el motivo «Nombre inapropiado» lleva la pista «Su nombre o su perfil ofende», pero el strike no mira el motivo: el primero solo silencia el chat 24 h y ninguna sanción toca foto, enlaces ni apodo. El silenciado sigue con su foto y enlaces a la vista; el suspendido los recupera iguales al volver. Quien reportó cree que algo se hizo con el perfil y no cambia nada. CU-27 RN-04 dice que no hay moderador, así que la vía de [[T-45a-reportar-y-quitar-una-foto-de|T-45a]] (que un moderador quite la foto) no existe.
- propuesta (Claude eligió, sin aprobar): depende de [[Q-43j-huecos-2-que-hace-una-sancion|Q-43j]]; la recomendada es que un strike con ese motivo vuelva la foto al icono y quite los enlaces.
- código (desde `bastion/src/`): `Bastion.Domain/Moderation/StrikePolicy.cs:20-24`; `Bastion.Server.Application/Moderation/PlayerReportService.cs:197-222`; `Bastion.Server.Application/Profiles/ProfilePhotoService.cs:83`; clave `ReportReasonInappropriateNameHint`.
- relacionado: [[T-239j-huecos-2-que-el-filtro-de|T-239j]] (filtro de palabras en los enlaces).
- hecho cuando: lo que promete la pista del motivo es lo que hace la sanción
- bloqueada por: Q-43j
