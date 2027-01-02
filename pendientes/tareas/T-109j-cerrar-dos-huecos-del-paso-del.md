---
tipo: tarea
id: T-109j
fecha: 2026-12-24
autor: jose
estado: pendiente
grupo: construir
---
# T-109j · Cerrar dos huecos del paso del segundo factor
- origen: revisión del código por correo del 2026-12-24 (`bastion2.0/context/revision-codigo-correo/revision-propuesta-2026-12-24.md`, sección 5). Jose decidió dejarlos fuera del código por correo (decisión nueva 6, opción A).
- hueco 1: dos intentos al mismo tiempo sobre el mismo paso terminan en la falla genérica, porque `TwoFactorVerifier.Verify` no atrapa `ConcurrentChangeException` (`Status` y `Attempts` son tokens de concurrencia). No regala intentos. El código por correo lo repetiría en `VerifyEmailCode`.
- hueco 2: el paso `TWO_FACTOR` no guarda para qué se abrió (entrar, activar o quitar). Con sesión de la misma cuenta, el token de un inicio de sesión sirve en el diálogo de Ajustes. No da más permisos (siempre pidió la contraseña), pero la fila de `AccessLog` y el texto del correo pueden decir «quitar» en lugar de «entrar».
- ampliación (segunda revisión, caso 21, confirmado por Fable): fuera del registro nadie atrapa `ConcurrentChangeException`; también fallan con la falla genérica dos primeros pasos a la vez y un cambio de contraseña mientras otro equipo confirma un código (no se aplica nada y reintentar funciona). Relacionadas: «que activar el segundo factor en dos equipos no deje una llave ajena» (resuelta en el PR #126) y «que abandonar la activación no borre la llave de otro paso» (resuelta en el PR #126).
- cambia con el PR #120 (segunda revisión, caso 30, rama del PR #120, confirmado por Fable): `VerifyEmailCode` tampoco atrapa el choque de concurrencia (el envío sí) y el correo puede decir «quitar» por «entrar» porque el uso lo pasa quien llama (`TwoFactorVerifier.cs:149-171, 254, 383-391`).
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: un choque se reintenta una vez, al entrar y en Ajustes. Falta: el paso sigue sin guardar para qué se abrió.
- hecho cuando: los dos huecos tienen una decisión (arreglar o aceptar) y lo que se arregle queda probado.
- bloqueada por: nada; conviene después del código por correo ([[T-100j-usar-y-quitar-el-segundo-factor|T-100j]]).
