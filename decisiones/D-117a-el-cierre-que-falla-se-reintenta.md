---
tipo: decision
id: D-117a
fecha: 2026-11-29
autor: angel
estado: vigente
tema: reglas
---
# D-117a · El cierre que falla se reintenta en memoria, sin pendiente de cierre
- Angel decidió (2026-11-29, al revisar CU-18 EX-01 y RN-11):
  - La partida solo tiene dos estados, `IN_PROGRESS` y `FINISHED`; `PENDING_CLOSE` desaparece de la base y de `MatchStatus`.
  - Si el cierre falla por cualquier motivo (base caída, dato malformado o error del código), el servidor registra un solo `ERROR` con identificador de incidencia, guarda la partida resuelta en memoria y reintenta el cierre completo. No distingue el tipo de falla.
  - Si el servidor se reinicia antes de cerrarla, el resultado se pierde y la partida se retoma como dice [[D-093a-la-reconexion-se-arma-con-la|D-093a]].
  - El jugador cuya acción terminó la partida recibe el error normal del servidor con el identificador de incidencia; los demás siguen viendo la partida en curso hasta que se cierre.
- porqué: un error de datos o de código no se arregla reintentando, y con o sin el estado intermedio los jugadores quedan bloqueados (RN-07) hasta que un programador corrige la base o el código; el estado solo agregaba una escritura, un aviso y la duda de qué guardar. Con el reintento en memoria, en cuanto se corrige el problema el siguiente intento cierra la partida sin reiniciar el servidor.
- Claude eligió (sin aprobar): reintentos a 1, 2, 4, 8 y 16 s y después cada 60 s mientras el servidor viva, como constantes de una `MatchClosurePolicy`; un servicio de fondo propio, separado de `MatchClockBackgroundService`, que deja de reintentar cada segundo cuando lo que falla es el cierre.
- descartado: el estado `PENDING_CLOSE` de CU-18 EX-01 y RN-11; distinguir por código de error de SQL Server entre falla de conexión y dato malformado; guardar el resultado en un archivo local.
- abierto: los requisitos se cambian en el PR Arclyne/requisitos-bastion#9 (REQ D-30), pendiente de fusionar: T-32a. José está de acuerdo (Angel, 2026-11-29).
- probado (2026-11-29, en vivo, Claude con el permiso de Angel): partida privada 8008 metida en la base con el reloj agotado y una restricción temporal que impedía `FINISHED`. El vigilante del reloj la cerró por tiempo, falló, quedó un solo `ERROR` con identificador y reintentos a 1, 2, 4, 8 y 16 s y luego cada minuto; con la base detenida (`docker stop`) los reintentos fallaron por red y el servidor siguió vivo; al volver la base y quitar la restricción, el reintento 9 la cerró (`TIMEOUT`, fin en el instante del reloj agotado) sin reiniciar. En pantalla, partida privada 9008 entre pedro_peon y marta_muros con el cierre bloqueado: al abandonar, pedro vio «No se pudo cerrar la partida. Inténtalo de nuevo.»; su jugada siguiente se rechazó («No se pudo enviar la jugada»; servidor: `refused… Operation=MovePawn`); al quitar el bloqueo, el siguiente reintento cerró la partida y los dos clientes recibieron la tablilla (Derrota y ¡Victoria!). El cliente no muestra el `IncidentId` (solo queda en el motivo de la falla y en el log).
- dónde vive: PR Arclyne/bastion#46, fusionado en main c040561 el 2026-11-29 (`MatchClosurePolicy`, `MatchClosureStore`, `MatchClosureRetryService`, `MatchClosureRetryBackgroundService`, `MatchGate`, script `11_remove_pending_close.sql`). Compila y pasan 1622 pruebas (Angel, 2026-11-29). Revisado contra el estándar v2.4; el identificador de incidencia sale de `Guid.NewGuid()` como en `LeaderboardService` (E-81).
