---
tipo: decision
id: D-318a
fecha: 2026-12-10
autor: angel
estado: vigente
tema: construir
---
# D-318a · La sala y la tarjeta de emparejados muestran el avatar de cada jugador
- Angel decidió (2026-12-10): «haz todos los arreglos» y «Sí, en un segundo PR» ([[T-103a-dibujar-el-avatar-en-sala-emparejamiento|T-103a]], B-4, la parte del servidor): el servidor manda el icono y la foto de cada jugador en `RoomMemberState`, `RoomInviteeState` y `MatchFoundParticipant` (`IconId`, `PhotoId`). El dominio tiene `ProfileAvatar` y lo llevan `RoomMember`, `MatchSearch` y `ConnectedPlayer`. El cliente dibuja un `AvatarView` en cada asiento de la sala y en la tarjeta de emparejados, y baja las fotos con `ProfilePhotoCache`.
- porqué: los círculos de la sala y la tarjeta de emparejados estaban vacíos porque el contrato no traía el avatar. La parte del cliente (Ajustes y «Buscar partida») ya entró en D-309a.
- Claude eligió (sin aprobar): un asiento ignora una foto que llega cuando ya cambió quién está sentado ahí.
- descartado: pedir el perfil de cada jugador por separado.
- dónde vive: rama `feature/language-nickname-avatars` sobre main 225cbcd, PR Arclyne/bastion#110 fusionado a main el 2026-12-10 (59e9a42). Pasan Domain 655, Application 824, Host 875 y Client 1940 pruebas. Revisado en el juego en la nube: foto de sofia_salto e icono 7 de pedro_peon en los dos asientos y en la tarjeta de emparejados de los dos clientes. Visto de paso: las fotos se dibujan cuadradas sobre el círculo (`AvatarView`, ya pasaba antes).
