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
- con la partida abierta ya hay arreglo: [[D-391j-al-volver-a-la-partida-vale|D-391j]], en la rama local `match-rival-status` de Jose, sin subir (`bastion2.0/context/revision-jugadas/10-ajuste-tarjeta-codigo.md`).
- código (desde `bastion/src/`): `Bastion.Client/Screens/MainMenu/MainMenuViewModel.cs:525`; `Bastion.Client/Screens/Navigator.cs:437-453`.
- relacionado: [[T-149j-huecos-no-abrir-la-partida-sin|T-149j]] (mismo camino). Conviene verlas juntas al revisar CU-19.
- hecho cuando: al entrar desde el menú, la tarjeta se quita si el rival ya regresó
- bloqueada por: nada
