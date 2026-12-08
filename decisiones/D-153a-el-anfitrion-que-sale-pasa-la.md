---
tipo: decision
id: D-153a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: reglas
---
# D-153a · El anfitrión que sale pasa la sala al siguiente jugador
- Angel decidió (2026-11-30): que el anfitrión salga de la sala de espera, o lo saque una sanción, no debe cerrar la sala a los demás. El anfitrión pasa al siguiente jugador. Con esto se cierra la pregunta de qué pasa con la sala cuando sale el anfitrión.
- porqué: Angel preguntó para qué hace falta el anfitrión y cómo lo resuelven otros juegos. El anfitrión solo importa antes de iniciar la partida (cambiar ajustes, expulsar, iniciar), y pasarlo es lo más simple de implementar.
- Claude eligió (sin aprobar):
  - El nuevo anfitrión es el jugador del asiento más bajo entre los que quedan (`WaitingRoom.PassHostToNextMember`), y queda listo como cualquier anfitrión.
  - Las invitaciones pendientes se retiran, porque el invitado entra buscando la sala por el apodo del anfitrión. El aviso de retiro lleva al anfitrión que las mandó, para que el cliente del invitado la encuentre.
  - Un anfitrión solo en la sala la sigue cerrando, como antes.
  - Sin cambio en la base: `Room.HostId` sigue siendo quien creó la sala.
  - El cliente no cambia, porque ya calcula quién es anfitrión con cada actualización de la sala.
- descartado: cerrar la sala para todos (lo que hacía antes); elegir al nuevo anfitrión por orden de llegada exacto, porque los asientos ya se acercan a ese orden.
- dónde vive: PR Arclyne/bastion#59 (rama `room-host-handover`), fusionado en main a295e34 el 2026-11-30. En el juego, al salir marta (asiento 1) pedro (asiento 2) quedó como anfitrión (2026-11-30). José no lo ha visto.
