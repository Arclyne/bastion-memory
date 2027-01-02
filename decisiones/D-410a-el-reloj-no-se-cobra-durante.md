---
tipo: decision
id: D-410a
fecha: 2027-01-02
autor: angel
estado: vigente
tema: reglas
---
# D-410a · El reloj no se cobra durante una falla y lo vencido se cierra primero
- sobre: [[D-398j-el-tiempo-de-una-falla-del|D-398j]], [[D-397j-antes-de-mover-pedir-tablas-o|D-397j]], [[T-110a-no-cobrar-el-tiempo-de-turno|T-110a]], CU-15, CU-17, CU-18.
- Angel aceptó (2027-01-02) las dos reglas que eligió José. Con esto queda contestada la [[Q-47j-si-el-reloj-no-se-cobra|Q-47j]]:
  - si el servidor pasa más de cinco segundos sin poder revisar los relojes, el turno empieza de nuevo con el reloj que tenía, y quien estaba desconectado recibe otro minuto.
  - antes de mover, pedir tablas o abandonar se cierra lo que ya había vencido: primero el reloj y después el minuto del ausente.
- porqué: nadie debe perder elo por una falla del servidor, y debe contar lo que pasó primero, no lo que el servidor revisó primero.
- límites: se cobran las fallas de menos de cinco segundos y las de una base que deja leer pero no guardar; el juego no se entera de la falla y su reloj sigue bajando en pantalla.
- falta: agregarlo a CU-15, CU-17 y CU-18.
- dónde vive: el PR Arclyne/bastion#132, sin fusionar.
