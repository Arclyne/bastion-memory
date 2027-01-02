---
tipo: tarea
id: T-284j
fecha: 2027-01-01
autor: jose
estado: pendiente
grupo: interfaz
---
# T-284j · No dejar pegada la tarjeta de conexión al entrar desde el menú
- origen: prueba en vivo de las jugadas (2027-01-01). Se vio en el juego con la partida abierta; el camino del menú solo se leyó en el código y Fable lo confirmó.
- gravedad: baja
- qué pasa: al volver a una partida desde el menú, el juego pide la partida y después crea su pantalla. Si el rival regresa entre las dos cosas, ese aviso no lo recibe nadie, y la tarjeta «perdió la conexión» puede quedarse aunque el rival siga jugando.
- con la partida abierta ya hay arreglo: [[D-391j-al-volver-a-la-partida-vale|D-391j]], en el PR Arclyne/bastion#131, abierto y sin fusionar (`bastion2.0/context/revision-jugadas/10-ajuste-tarjeta-codigo.md`).
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/MainMenuViewModel.cs:525`; `Bastion.Client/Screens/Navigator.cs:437-453`.
- relacionado: [[T-149j-huecos-no-abrir-la-partida-sin|T-149j]] (mismo camino). Conviene verlas juntas al revisar CU-19.
- otro caso de la misma tarjeta (2027-01-02, visto en el juego): después de una falla del servidor, el rival ausente tiene otro minuto ([[D-398j-el-tiempo-de-una-falla-del|D-398j]]), pero la tarjeta se queda en 0:00 porque el servidor no avisa que volvió a contar.
- avance (2027-01-02): resuelta en el PR Arclyne/bastion#133, abierto y sin fusionar ([[D-399j-el-juego-vuelve-solo-a-la|D-399j]]): el juego pregunta al entrar al tablero y cuando la tarjeta llega a 0:00. Lo segundo se vio en el juego. Borrar esta tarea cuando se fusione.
- hecho cuando: al entrar desde el menú, la tarjeta se quita si el rival ya regresó
- bloqueada por: nada
