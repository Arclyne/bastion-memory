---
tipo: pregunta
id: Q-30j
fecha: 2026-12-24
autor: jose
estado: contestada por D-409a
grupo: proyecto
---
# Q-30j · Huecos: qué hace un peón que no tiene ninguna jugada
- **Contestada** (2027-01-02): el turno de quien no tiene jugadas pasa solo ([[D-409a-el-turno-de-quien-no-tiene|D-409a]]). El archivo se borra con la [[T-304j-angel-quitar-los-enlaces-a-cuatro|T-304j]].
- qué hay que decidir: en partidas de cuatro un peón puede quedar sin jugadas legales, porque la regla del camino ignora los peones. Opción A: el turno pasa solo. Opción B: un botón «Pasar» que solo aparece cuando no hay jugadas. Opción C: rechazar el muro que lo encierra contando los peones.
- qué se sabe: en partidas de dos no puede pasar (`Bastion.Domain/Matches/Walls/WallPolicy.cs:63-75`). CU-13 y CU-14 no dicen nada.
- avance (2027-01-01): Jose eligió la A y ya está en el PR Arclyne/bastion#131, sin fusionar ([[D-392j-el-turno-de-quien-no-tiene|D-392j]]). Falta el visto bueno de Angel.
- bloquea: [[T-139j-huecos-resolver-el-peon-sin-ninguna|T-139j]].
