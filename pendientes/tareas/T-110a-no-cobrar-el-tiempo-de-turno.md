---
tipo: tarea
id: T-110a
fecha: 2026-12-22
autor: angel
estado: pendiente
grupo: construir
---
# T-110a · No cobrar el tiempo de turno mientras la base está caída
- porqué: si la base se cae con el servidor ya encendido, nadie puede mover, pero `Match.HasClockRunOut` sigue contando desde `TurnStartedAt`. Al volver la base, el jugador en turno pierde por tiempo o se le descuenta la caída. Además, `MatchConnectionWatcher` no puede guardar a quien se desconecta en ese rato, y su rival podría no recibir la victoria a los 60 s. Deducido del código el 2026-12-22, sin reproducir.
- propuesta de Claude (sin aprobar): no cobrar el tiempo en que el servidor no pudo aceptar jugadas, como en un reinicio ([[D-093a-la-reconexion-se-arma-con-la|D-093a]]).
- hecho cuando: Angel decide cómo se mide la caída, y con la base detenida a mitad de una partida nadie pierde tiempo ni la partida por ella. Probado con `docker stop`.
- bloqueada por: esa decisión. No la cubre [[D-333a-el-servidor-espera-a-la-base|D-333a]], que solo aplica al arranque.
