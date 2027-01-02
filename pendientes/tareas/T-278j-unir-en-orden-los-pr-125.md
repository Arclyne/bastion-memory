---
tipo: tarea
id: T-278j
fecha: 2026-12-31
autor: jose
estado: pendiente
grupo: proyecto
---
# T-278j · Unir en orden los PR 125 a 133 y correr el script 26
- porqué: siguen la misma cadena que los de la [[T-274j-unir-en-orden-los-cuatro-pr|T-274j]] y van después: Arclyne/bastion#125 (contraseña), #126 (dos pasos), #127 (perfil), #128 (tarjeta y arreglos de la revisión general), #129 (buscar partida), #130 (salas privadas), #131 (mover el peón y colocar un muro), #132 (final de la partida) y #133 (reconexión). Antes de unir cada uno hay que revisar que apunte a main.
- cada quien corre en su base el script 26, además del 22 al 25, y actualiza juntos el servidor y el juego. En el #129 no hay aviso si se olvida: la versión sigue en 0.2.0, y «Cancelar» y «Sigo aquí» fallan; en el #130 falla «Salir» de la sala. El #131 y el #132 no cambian los mensajes entre los dos, pero conviene actualizar primero el servidor. El #133 sí los cambia: el servidor nuevo desconecta a un juego anterior cada 45 segundos. Traen reglas nuevas que Angel debe confirmar (Q-30j, Q-33j y [[Q-47j-si-el-reloj-no-se-cobra|Q-47j]]).
- tres pruebas de partidas completas, que piden una base real, se rompen al unir el #121 y se arreglan al unir el #128. En GitHub nadie las corre.
- hecho cuando: los nueve están en main, las tareas marcadas «resuelta» se borraron, y el mapa y las fichas de CU-04 a CU-19 se actualizaron desde main.
- bloqueada por: la T-274j.
