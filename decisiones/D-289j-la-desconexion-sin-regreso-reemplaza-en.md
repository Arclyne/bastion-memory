---
tipo: decision
id: D-289j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: reglas
---
# D-289j · La desconexión sin regreso reemplaza en parte las reglas de noviembre
- sobre: [[T-96j-decidir-la-partida-cuando-un-jugador|T-96j]] (lote 8), [[D-094a-la-victoria-por-desconexion-llega-sola|D-094a]], [[D-095a-si-todos-pierden-la-conexion-decide|D-095a]], [[D-147a-el-elo-de-cuatro-jugadores-se|D-147a]], [[D-281j-la-regla-de-la-desconexion-vive|D-281j]], [[D-287j-el-servidor-decide-la-conexion-perdida|D-287j]], [[D-288j-la-tarjeta-de-espera-solo-dice|D-288j]], [[CU-17-abandonar-partida|CU-17]], [[CU-18-finalizar-partida|CU-18]], [[CU-19-reconectar-partida|CU-19]], [[CU-25-consultar-ranking|CU-25]] y [[CU-26-consultar-historial-partidas|CU-26]].
- José decidió (2026-12-09, «Sí, lote 8», después de aprobar los lotes 3 y 7 que ya aplican la regla): quedan escritos los cambios que la regla de la desconexión hace a las decisiones de Angel, a los requisitos y al SAD, y el aviso para Angel.
- qué se reemplaza:
  - de D-094a se queda la pantalla (sin «Reclamar victoria», cuenta regresiva de `MatchConnectionPolicy.ReturnDelay`, vuelta directa al iniciar sesión, ícono de la propia caída); cambia el final: quien no vuelve ya no pierde por abandono, la partida se decide con la regla de D-281j y termina por `Disconnection`, sin elo; la tarjeta del rival solo dice «Reconectando...» (D-288j).
  - de D-095a, con dos jugadores: si los dos están fuera se aplica la regla al vencer el plazo del que lleva más tiempo fuera, sin elo (es la idea que Angel dejó abierta en su «descartado (por ahora)»). Con cuatro jugadores y todos fuera sigue decidiendo el reloj de turno.
  - D-147a se extiende: quien sale por desconexión no es rival de nadie y los duelos se reparten solo entre los que tienen elo (K entre los rivales que cuentan, pregunta 9 de la propuesta).
- porqué: una caída no debe costar elo ni contar como abandono (D-278j); los requisitos, el SAD y el vault tienen que contar la misma regla que el código.
- Claude eligió (sin aprobar):
  - marcar D-094a y D-095a como `reemplazada en parte por D-289j` cambiando solo su línea `estado:`, como pide `CLAUDE.md` del vault y como se hizo con D-104j; el resto de las notas de Angel no se tocó.
  - la lista de cambios de los requisitos se hizo sobre `Arclyne/requisitos-bastion` en GitHub (29 de noviembre), leída en una copia aparte; la carpeta `context/requisitos-bastion` es del 7 de octubre y no se tocó. El SAD se leyó en su rama principal del 6 de diciembre.
  - la regla vive en un flujo alterno nuevo de CU-19 y CU-18 la cita; CU-17 pierde FA-06, FA-07 y RN-07, y RN-06 dice qué cuenta como abandono.
- dónde vive: lista de cambios en `bastion2.0/context/revision-desconexion/cambios-requisitos-sad.md` (requisitos CU-17, CU-18, CU-19, CU-25 y CU-26; SAD: glosario, CRN-06, funciones clave, QAS-05, V-08 con su diagrama y la tabla de transición). Aviso en `bastion2.0/context/revision-desconexion/aviso-angel.md`, sin enviar. Ni los requisitos ni el SAD se corrigieron: falta que José y Angel decidan quién lo hace (T-96j).
