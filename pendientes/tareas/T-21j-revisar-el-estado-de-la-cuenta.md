---
tipo: tarea
id: T-21j
fecha: 2026-11-27
autor: jose
estado: pendiente
grupo: construir
---
# T-21j · Revisar el estado de la cuenta entre los dos pasos del inicio de sesión
- consecuencia (segunda revisión de huecos, caso 16, confirmada por Fable leyendo main 42f324ec): la sanción cierra las sesiones abiertas, pero una sesión abierta en esta ventana nace después del cierre y dura 24 h; ni la cola ni las salas revisan el estado de la cuenta, así que un suspendido o baneado puede buscar clasificatorias y entrar a salas ese día. Gravedad: media, poco probable; alta para el baneo. CU-09 FA-05, CU-10 FA-03 y CU-11 PRE-03 piden rechazarlo.
- también con el código por correo (segunda revisión, caso 29, rama del PR #120, confirmado por Fable): el strike no invalida el paso pendiente; `SendEmailCode`, `Verify` y `VerifyEmailCode` solo revisan el bloqueo por intentos y el estado de la cuenta solo se mira en la contraseña, así que hoy se le envía correo a una cuenta suspendida y puede entrar en esos 5 min (`TwoFactorVerifier.cs:124, 157, 215-226`; `LoginService.cs:91-123, 164-179`). El «hecho cuando» debe incluir `CompleteLogInWithEmailCode` y `SendEmailCode`.
- consecuencia en perfil y consultas (segunda revisión, caso 49, confirmado por Fable): en esa sesión de 24 h el suspendido ve ranking e historial y edita su perfil, porque solo se revisa el tipo de cuenta, y su propia tarjeta le dice «Este jugador ya no está disponible.» (`SessionVerifier.cs:78-90`; `ProfileQueryService.cs:94-100`).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#121, fusionado el 2027-01-02: el estado y las sanciones se revisan también al entrar con un código. Falta: a una cuenta suspendida todavía se le manda el correo con el código.
- hecho cuando: `CompleteLogIn` vuelve a revisar `AccountStatus` (pendiente, suspendida, baneada, borrada) antes de abrir la sesión, y no solo el bloqueo por intentos.
- bloqueada por: nada; falta decidir qué responde si el estado cambió entre los dos pasos.
