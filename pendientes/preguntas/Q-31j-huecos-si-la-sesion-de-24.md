---
tipo: pregunta
id: Q-31j
fecha: 2026-12-24
autor: jose
estado: abierta
grupo: proyecto
---
# Q-31j · Huecos: si la sesión de 24 horas se renueva con el uso
- qué hay que decidir: Opción A: renovar la sesión mientras se usa. Opción B: dejarla fija y que todas las pantallas lleven al inicio de sesión, y en partida avisar que el reloj sigue.
- qué se sabe: `Bastion.Domain/Sessions/Session.cs:7, 18, 54-57`; en partida la sesión vencida termina en derrota por tiempo con elo.
- bloquea: [[T-112j-huecos-avisar-y-llevar-al-inicio|T-112j]].
- avance (José, 2026-12-29): la sesión sigue fija y las vencidas se cierran solas ([[D-349j-las-sesiones-vencidas-se-cierran-solas|D-349j]]), y todas las pantallas llevan al inicio ([[D-350j-el-menu-deja-salir-y-volver|D-350j]]). Queda abierto si en la partida se avisa antes de que venza.
