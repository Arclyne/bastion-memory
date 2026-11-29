---
tipo: decision
id: D-116a
fecha: 2026-11-29
autor: angel
estado: reemplazada por D-117a
tema: reglas
---
# D-116a · Si la base está caída al cerrar, el resultado se queda en memoria
- Angel decidió (2026-11-29, al leer CU-18 de requisitos-bastion@214f749): si al cerrar una partida la base no responde ni para marcarla `PENDING_CLOSE`, el servidor guarda el resultado en memoria y sigue reintentando el cierre. Si el servidor se reinicia antes de lograrlo, el resultado se pierde.
- porqué: CU-18 EX-01 pide reintentar y, si se agotan los reintentos, marcar la partida pendiente de cierre (RN-11), pero eso también escribe en la base; el caso supone que la base responde (PRE-03) y no dice qué hacer si no. Al perderse, la partida sigue `IN_PROGRESS` y al arrancar el servidor la retoma como dice [[D-093a-la-reconexion-se-arma-con-la|D-093a]], así que nadie queda bloqueado para siempre (RN-07).
- descartado: guardar el resultado en un archivo local para sobrevivir al reinicio.
- abierto: la política de reintentos (cuántos, cada cuánto); quién reintenta las partidas que ya quedaron `PENDING_CLOSE` (al arrancar o con un proceso periódico); el aviso de «el resultado se aplicará más tarde», que no existe (solo `MatchEndedNotification`). José no lo ha visto.
- dónde vive: sin código; `PendingClose` sigue sin usarse (CU-18).
