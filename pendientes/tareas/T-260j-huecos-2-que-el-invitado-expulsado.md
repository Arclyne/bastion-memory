---
tipo: tarea
id: T-260j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-260j · Huecos 2: que el invitado expulsado no vuelva a la sala con otra cuenta
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/45-social-invitado.md`, N1 y el hallazgo nuevo de Fable); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: media, poco probable
- qué pasa: el veto de una sala guarda ids de cuenta y cada «Jugar como invitado» crea una cuenta nueva, así que un invitado expulsado sale, entra otra vez como invitado y vuelve con el mismo código. El anfitrión leyó «Saldrá de la sala y no podrá volver a entrar a esta sala, aunque tenga el código. No es una sanción.» y el expulsado «No puedes volver a entrar a esa sala.»: el texto promete de más (CU-12 RN-03 habla de «su cuenta»). Solo lo frena el tope de 5 invitados por hora por dirección. El contador de códigos de sala fallidos también va por cuenta y se reinicia igual (baja).
- propuesta (Claude eligió, sin aprobar): según [[Q-38j-huecos-2-como-frenar-al-invitado|Q-38j]] (cómo frenar al invitado que vuelve): vetar también por la dirección de quien entró como invitado, o ajustar el texto a lo que el juego puede cumplir.
- código (desde `bastion/src/`): `Bastion.Domain/Rooms/WaitingRoom.cs:13, 58-61, 126, 185`; `Bastion.Server.Application/Rooms/RoomRegistry.cs:363-367, 377, 390-400`; `Accounts/Guests/GuestEntryService.cs:53, 89-95`; `Bastion.Domain/Accounts/GuestPolicy.cs:10`; `Bastion.Client/Screens/MainMenu/Rooms/KickPlayerDialogView.cs:26`.
- relacionado: «avisar y vetar bien al expulsado» (resuelta en el PR #130), [[T-183j-huecos-2-que-un-invitado-sancionado|T-183j]].
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#124, fusionado el 2027-01-02: el anfitrión lee que el veto es de esa cuenta. Falta: el texto del expulsado.
- hecho cuando: el texto de expulsión dice lo que el juego cumple, también con invitados
- bloqueada por: [[Q-38j-huecos-2-como-frenar-al-invitado|Q-38j]]
