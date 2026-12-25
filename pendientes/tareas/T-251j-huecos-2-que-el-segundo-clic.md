---
tipo: tarea
id: T-251j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-251j · Huecos 2: que el segundo clic no responda otra solicitud
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/40-social-repeticiones.md`, H4, H5, H7 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable (dos o más solicitudes en la pestaña y la respuesta llega entre los dos clics)
- qué pasa: en la lista de solicitudes, la fila respondida desaparece y la lista se rehace; la siguiente sube con sus botones activos, así que el segundo clic acepta, rechaza o cancela otra solicitud sin verla, y no se deshace sin eliminar al amigo o reenviar. El aviso emergente no tiene bandera de ocupado: un doble clic manda dos aceptaciones, quita «Ahora son amigos» y deja «Esta solicitud ya no está disponible.» (la amistad sí queda). Una recarga que llega a media respuesta revive la fila respondida (muy raro). La raíz común: `Respond` no tiene guarda propia y depende de que cada vista apague sus botones.
- propuesta (Claude eligió, sin aprobar): una guarda en `Respond` que ignore la fila ocupada, ignorar clics un instante después de rehacer la lista y quitar filas por su identificador.
- código (desde `bastion/src/Bastion.Client/Screens/MainMenu/`): `Friends/Requests/FriendRequestsViewModel.cs:216-220, 245-250, 261-270, 320-326, 369-384`; `FriendRequestsView.cs:90`; `FriendRequestRowView.cs:68`; `FriendRequestToast.cs:72-77`.
- relacionado: [[T-249j-huecos-2-casos-menores-de-concurrencia|T-249j]] (dos aceptaciones a la vez pasan de 100 amigos), [[T-161j-huecos-aclarar-los-mensajes-menores-de|T-161j]].
- otra causa (segunda revisión, caso 46, confirmado por Fable, media, poco probable): una solicitud nueva reemplaza el aviso emergente sin esperar, así que un clic puede responder a otra persona de la que el jugador creía; si B llega mientras se acepta a A, «Ahora son amigos» queda sobre el aviso de B (`FriendRequestsViewModel.cs:209, 222-229, 281-288, 299-302`).
- hecho cuando: un doble clic en la lista o en el aviso solo responde la solicitud que el jugador vio
- bloqueada por: nada
