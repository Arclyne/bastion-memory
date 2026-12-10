---
tipo: decision
id: D-298j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: construir
---
# D-298j · Demasiados intentos solo sale al iniciar sesión
- sobre: [[T-98j-decir-menos-en-los-mensajes-del|T-98j]], lote 4, y los dos avisos del bloqueo de [[D-295j-los-avisos-de-bloqueo-y-suspension|D-295j]].
- Claude eligió (al aplicar el lote): la restricción nueva `TooManyAttempts` (`AccountRestrictedException.ForLockStarted`) solo la usa `LoginService.RejectPassword`. Cambiar la contraseña (`PasswordChangeService`) y el segundo factor (`TwoFactorSettingsService`, `TwoFactorVerifier`) siguen respondiendo `Locked`, con los textos de bloqueo que ya tienen sus pantallas. La falla nueva sigue llevando los minutos del bloqueo, aunque la pantalla de inicio no los muestre con este aviso.
- Jose decidió (2026-12-09): leyó el alcance en el reporte del lote 4 y respondió «Sí, haz el commit».
- porqué: D-295j pidió los dos avisos en la pantalla de inicio; las otras pantallas piden la contraseña a alguien que ya inició sesión y tienen su propio aviso de bloqueo.
- se mantiene: mientras dure el bloqueo, cualquier contraseña recibe «Cuenta bloqueada por N minutos» y el bloqueo no se alarga (probado en el juego con la correcta y con una equivocada).
- dónde vive: commit 3616373 en `generic-client-messages` (PR Arclyne/bastion#91). `RestrictionReason.TooManyAttempts` se agregó al final del contrato: servidor y clientes se actualizan juntos, también el servidor de la máquina virtual.
