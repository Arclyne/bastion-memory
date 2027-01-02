---
tipo: tarea
id: T-250j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-250j · Huecos 2: que el doble clic en la tarjeta de perfil no abra el reporte ni rete
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/40-social-repeticiones.md`, H2 y N1); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media (abrir el reporte: común con doble clic; retar sin confirmar: poco probable)
- qué pasa: en la tarjeta de perfil, «Añadir amigo» y «Aceptar» se ocultan mientras se envía y el siguiente botón ocupa su lugar. El segundo clic de un doble clic abre el reporte; si la aceptación ya terminó, cae en «Retar a jugar», que siendo anfitrión de una sala invita sin confirmar. En el aviso emergente de solicitud, «Rechazar» se oculta antes de responder y el segundo clic cae en lo que haya debajo. Mismo patrón que «que cerrar un diálogo de la partida no mueva el peón» (resuelta en el PR #131) y «que un doble clic no cree la cuenta sin revisión» (resuelta en el PR #123), en otro lugar.
- prueba en el juego propuesta (sin correr, pide el OK de José): doble clic en «Añadir amigo» y en «Aceptar» desde la tarjeta de perfil, para ver si Gum deja el hueco del botón oculto (el código sugiere que no: seis botones no caben en la tarjeta).
- propuesta (Claude eligió, sin aprobar): desactivar los botones mientras se envía en lugar de ocultarlos, para que nada cambie de lugar.
- código (desde `bastion/src/Bastion.Client/`): `Screens/MainMenu/Profile/PlayerCardActionsViewModel.cs:81, 88, 183`; `PlayerCardView.cs:15-16, 46, 429-434, 482-498`; `Screens/Navigator.cs:465-468`; `Rooms/PrivateRoomViewModel.cs:361-366`; `Friends/Requests/FriendRequestsViewModel.cs:235-236`.
- hecho cuando: un doble clic en la tarjeta o en el aviso no llega a otro botón
- bloqueada por: nada
