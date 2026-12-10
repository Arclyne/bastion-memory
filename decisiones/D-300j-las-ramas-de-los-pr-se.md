---
tipo: decision
id: D-300j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: construir
---
# D-300j · Las ramas de los PR se ponen al día con main por merge
- sobre: PR Arclyne/bastion#89 ([[T-96j-decidir-la-partida-cuando-un-jugador|T-96j]]), #90 ([[T-97j-quitar-de-la-bitacora-la-estructura|T-97j]]) y #91 ([[T-98j-decir-menos-en-los-mensajes-del|T-98j]]), después de que entró a main el PR #88 (pruebas aisladas del Host y de la red, puertos de la aplicación por constructor; main 3fecb66).
- Jose pidió (2026-12-09): «hay conflictos con esta rama https://github.com/Arclyne/bastion/pull/89, soluciona los conflictos»; después, para #90 y #91, «Sí, resuélvelos».
- Claude eligió (sin aprobar), al resolver:
  - juntar main en cada rama con merge y subir sin forzar, para no cambiar commits que ya están en GitHub;
  - #89 (merge ed65e0a): main borró `TestMatchHistoryContractTranslator`, así que la prueba del indicador de elo pasó a `TestMatchHistoryClient`; `TestMatchContractTranslator` quedó como en main más el caso `Disconnection`. Dos choques que git no marcó salieron al compilar: una prueba de main leía `HistoryLineup.IsRanked`, que la rama quitó, y `FakeMatchClockService` necesitaba `ResolveAbsences`;
  - #90 (merge eb4294f): en `AccountService` y `RegistrationService` del Host quedan los puertos por constructor de main y el registro de fallas sin IP de la rama;
  - #91 (merges 877b741 y 0246e0f): primero la rama ya resuelta de #90 y después la de #89, con las mismas resoluciones. El caso `TooManyAttempts` de `TestAccountContractTranslator` se quitó porque la prueba de main `TestAccountClient.LogIn_RestrictedFault_ThrowsSameRestriction` recorre todos los valores de `RestrictionReason`.
- porqué: seguir la forma de probar que dejó el PR #88 (cada motivo de rechazo se prueba a través del cliente de red real) sin perder lo que agregó cada rama.
- probado (2026-12-09): las tres ramas compilan sin avisos y pasan 4,130, 3,985 y 3,987 pruebas. En el juego, en el puerto 8001: partidas clasificatorias 1110, 1112 y 1113 hasta la meta; partida 1111 decidida por desconexión sin elo, con «Sin elo» en el historial; registro rechazado por nombre ocupado, sin crear cuenta; código de sala que no existe con el texto nuevo.
- consecuencia: GitHub dice que los tres se pueden fusionar. El orden sigue siendo #89, #90 y #91 ([[D-299j-el-main-local-junta-desconexion-bitacora|D-299j]]); hasta entonces #91 muestra también los commits de los otros dos.
- descartado: rebase de las ramas, porque obliga a forzar el push y cambia commits que ya están en los PR.
