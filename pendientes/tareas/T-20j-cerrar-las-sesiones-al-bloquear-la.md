---
tipo: tarea
id: T-20j
fecha: 2026-11-27
autor: jose
estado: pendiente
grupo: construir
---
# T-20j · Cerrar las sesiones al bloquear la cuenta
- nota (segunda revisión de huecos, caso 24, confirmada por Fable leyendo main 42f324ec, media): el «bloqueada por» ya no es cierto, el cierre de sesiones existe (`PasswordChangeService.cs:97-98, 142-165`). Hoy bloquearse en el diálogo del segundo factor no cierra sesiones (`TwoFactorSettingsService.cs:158-168`) y en cambiar contraseña sí; CU-04, CU-05 y CU-06 FA-04 piden cerrarlas. El mismo bloqueo se dice distinto en cada pantalla (minutos y sigue dentro; «Tu sesión terminó» sin minutos; «Cuenta bloqueada por {0} minutos»). Decidir junto con [[T-121j-huecos-no-sacar-al-dueno-con|T-121j]] y [[T-122j-huecos-separar-los-fallos-de-ajustes|T-122j]].
- avance (2026-12-30, cotejado leyendo el código): resuelta en el código del PR Arclyne/bastion#122, sin fusionar; borrar esta tarea cuando se fusione. El bloqueo por códigos equivocados en Ajustes no cierra sesiones, a propósito.
- avance (2026-12-31, cotejado leyendo el código): el bloqueo por códigos equivocados en Ajustes ya cierra las sesiones ([[D-362j-bloquearse-con-codigos-en-ajustes-tambien|D-362j]]), en el PR Arclyne/bastion#128, sin fusionar. Con eso queda completa.
- hecho cuando: al bloquearse una cuenta, como pide CU-06 FA-04, el servidor cierra sus sesiones abiertas, el cliente vuelve al inicio de sesión y hay una prueba que lo cubre.
- bloqueada por: no existe en el repositorio ningún método que cierre las sesiones de una cuenta. Hoy, si el jugador se bloquea en Ajustes, su sesión sigue abierta (PR Arclyne/bastion#42).
