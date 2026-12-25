---
tipo: pregunta
id: Q-34j
fecha: 2026-12-24
autor: jose
estado: abierta
grupo: hallazgos
---
# Q-34j · Huecos: si el abandono con el cierre pendiente se aplica
- qué hay que decidir: CU-17 EX-01 dice que el abandono que falla no se aplica y el jugador sigue en la partida. El código guarda el resultado en memoria y lo aplica cuando vuelve la base (D-117a), con elo. ¿Manda el caso de uso o el código? Si manda el código, hay que corregir CU-17 y el mensaje.
- qué se sabe: `Bastion.Server.Application/Matches/Closure/MatchCloser.cs:169-180`; `MatchClosureRetryService.cs:41-54`; T-32a.
- bloquea: [[T-141j-huecos-mostrar-bien-el-cierre-pendiente|T-141j]] y [[T-150j-huecos-guardar-el-resultado-pendiente-para|T-150j]].
