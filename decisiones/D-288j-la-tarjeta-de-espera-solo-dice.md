---
tipo: decision
id: D-288j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: interfaz
---
# D-288j · La tarjeta de espera solo dice reconectando
- sobre: [[T-96j-decidir-la-partida-cuando-un-jugador|T-96j]], [[D-287j-el-servidor-decide-la-conexion-perdida|D-287j]] (la falla que encontró su prueba), [[D-283j-la-pantalla-cuenta-la-desconexion-y|D-283j]] y [[CU-19-reconectar-partida|CU-19]].
- José decidió (2026-12-09): «arregla la tarjeta, y el mensaje de espera no debería dar tanta información, basta con que diga reconectando».
- qué cambia: cuando un rival que perdió la conexión sale de la partida, la pantalla lo olvida; la tarjeta pasa al siguiente rival que siga fuera o desaparece, y ya se ve el aviso de que salió. La segunda línea de la tarjeta ahora solo dice «Reconectando...» («Reconnecting...» en inglés), igual en dos y en cuatro jugadores; el título con el nombre del rival y la cuenta regresiva se quedan.
- porqué: en cuatro jugadores la tarjeta se quedaba en 0:00 hasta el final de la partida y tapaba el aviso de salida; la falla venía de main.
- Claude eligió (sin aprobar): el título «X perdió la conexión» se queda, porque dice quién falta; la segunda línea es un texto fijo en lugar de un texto armado por la pantalla, y se borró el texto aparte de cuatro jugadores; la clave del texto de la tarjeta sigue separada de «Reconectando...» de la propia conexión, para que cada pantalla pueda cambiar su texto sin mover la otra.
- probado (2026-12-09): pruebas del cliente sin fallas ni avisos de compilación (cinco casos nuevos: salir el rival ausente, salir de otra partida, salir otro rival que no estaba fuera, dos rivales fuera y dejar de escuchar al cerrar); mutantes 6 de 6 mueren. En el juego, clasificatoria de cuatro: Marta cayó y diez segundos después Luis; la tarjeta dijo «Reconectando...» y en el cliente en inglés «Reconnecting...»; cuando salió Marta la tarjeta pasó a Luis con sus segundos restantes; cuando salió Luis desapareció y se vio «luis_quo perdió la conexión y salió de la partida.». Sofía abandonó, Pedro ganó, Luis y Marta quedaron tercero y cuarto sin elo y sin cambio en su estadística. Los registros de los clientes no tienen avisos ni errores.
- sin probar: la tarjeta en una partida de dos jugadores con el texto nuevo (usa el mismo código que en cuatro).
- dónde vive: rama local `disconnection-outcome` en el worktree `bastion2.0/wt-desconexion`, noveno commit, sin push.
