---
tipo: tarea
id: T-191j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-191j · Huecos 2: casos menores de repeticiones en salas y retos
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/11-salas-repeticiones.md`, H1, H2, H6, H8, H9, H10, N1 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- «Estoy listo» con doble clic se desmarca (`Bastion.Client/Screens/MainMenu/Rooms/PrivateRoomViewModel.cs:427-442`).
- «Iniciar partida» se reactiva entre la respuesta y el aviso de partida; el segundo clic da «Algo salió mal. Vuelve a intentarlo.» (`:444-482`).
- escribir el código de una sala cuya partida ya empezó cuenta como intento fallido y puede llevar a «Probaste demasiados códigos…»; CU-11 FA-03 no lo cuenta (`Bastion.Server.Application/Rooms/RoomRegistry.cs:369-374`; `RoomKeeper.cs:255-263`).
- volver a retar al mismo amigo en una sala de dos dice «Tu sala no tiene plazas libres…» en vez de «Ya le enviaste un reto. Le quedan {0} s.» (`PrivateRoomViewModel.cs:351-355`); CU-23 FA-05.
- tras un rechazo se puede retar otra vez sin espera; el amigo solo puede rechazar o eliminarlo (`RoomRegistry.cs:236-251, 290`); CU-23 RN-03 solo limita a uno pendiente.
- en sala de cuatro, el pie del anfitrión nombra solo al primer retado (`PrivateRoomViewModel.cs:783-800`).
- salir y pulsar enseguida «Abrir sala», retar o aceptar puede dar «Ya estás en una sala.» sin sala en pantalla, porque salir es de una vía (`:532-535`).
- la respuesta de una expulsión cierra el diálogo de expulsar que esté abierto, aunque sea el de otro jugador (`:518`).
- avance (2027-01-01): resuelto en parte en el PR Arclyne/bastion#130, fusionado el 2027-01-02. Listos: el doble clic en «Estoy listo» ([[D-378j-en-las-salas-enter-contesta-y|D-378j]]), «Iniciar partida» ([[D-379j-la-sala-avisa-lo-que-paso|D-379j]]), el código de una partida empezada ([[D-382j-el-expulsado-que-ya-habia-salido|D-382j]]) y salir y abrir otra enseguida ([[D-380j-salir-de-la-sala-espera-la|D-380j]]). Falta lo demás.
- hecho cuando: cada caso tiene su arreglo o una decisión de dejarlo
- bloqueada por: nada
