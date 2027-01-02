---
tipo: tarea
id: T-124j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-124j · Huecos: aclarar los mensajes menores de seguridad
- origen: revisión de huecos y mensajes del 2026-12-24 (`bastion2.0/context/revision-huecos/huecos-y-mensajes.md`, área 2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: baja
- «No pudimos cambiar la contraseña» cuando sí se cambió: la base falla entre guardar la contraseña y la bitácora (muy poco probable).
- «No pudimos confirmar el cambio» deja el diálogo listo para reintentar; si el cambio sí se aplicó, reintentar con la contraseña vieja cuenta como fallo.
- el aviso de bloqueo es impersonal; falta decir que quizá no fue él (ver [[T-115j-huecos-frenar-el-bloqueo-de-una|T-115j]]).
- en el diálogo del segundo factor dice «Tu sesión terminó. Inicia sesión de nuevo.» pero no lo saca.
- cada activación crea una llave nueva con la misma etiqueta y nada dice que hay que borrar la entrada vieja de la app; no se comprobó cómo trata Google Authenticator dos entradas con el mismo nombre.
- relacionado: «cerrar las sesiones al bloquear la cuenta» (resuelta en el PR #122) (el bloqueo desde el segundo factor no cierra sesiones), T-26j.
- más (segunda revisión, caso 24, confirmado por Fable): si otra persona bloquea la cuenta con el diálogo abierto, el dueño lee «Demasiados intentos…» sin haber fallado y la entrada recién escaneada queda inútil porque al reintentar se genera otra llave (`TwoFactorVerifier.cs:77-85`). Con la sesión cerrada desde fuera, la salida real es «Cerrar sesión» en el mismo panel y el texto no la nombra; al desactivar a medias el segundo factor sigue activo, así que el texto debe depender de la dirección (no decir «borra la entrada» al desactivar).
- más (segunda revisión, caso 26, confirmado por Fable, baja): «La verificación en dos pasos quedó desactivada.» podría decir que ya se puede borrar la entrada de Bastión de la app (`TwoFactorSettingsViewModel.cs:427-433`).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: con la sesión terminada, el diálogo del segundo factor lleva al inicio; explicar el bloqueo se descartó ([[D-352j-los-avisos-de-cuenta-no-dan|D-352j]]). Siguen igual los puntos de la contraseña y los de la entrada vieja en la app.
- avance (2026-12-31, cotejado leyendo el código): en los PR Arclyne/bastion#125 y #126, fusionados el 2027-01-02, quedaron los puntos de la contraseña y el de borrar la entrada vieja de la aplicación.
- hecho cuando: cada mensaje dice lo que pasó y qué puede hacer el jugador
- bloqueada por: nada
