---
tipo: decision
id: D-295j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: construir
---
# D-295j · Los avisos de bloqueo y suspensión dicen cuánto duran
- sobre: [[T-98j-decir-menos-en-los-mensajes-del|T-98j]] (propuesta de mensajes del cliente, secciones 3.4 y 4.1).
- Jose decidió (2026-12-09), al revisar la propuesta:
  - «Cuenta bloqueada por {0} minutos» se queda para cuando se intenta entrar a una cuenta que ya está bloqueada; él lo dijo «con las contraseñas correctas».
  - «Demasiados intentos» va en el momento en que la cuenta se bloquea por intentos.
  - «Varios jugadores te reportaron. Podrás volver a iniciar sesión el {0}.» se queda tal cual, para saber el tiempo después del bloqueo.
  - los mensajes propuestos deben leerse de forma natural, como lenguaje humano.
  - a «¿El aviso de cuenta bloqueada sale con cualquier contraseña?» respondió «Sí, con cualquiera»: mientras dure el bloqueo sale con cualquier contraseña, como hoy (`LoginService` no revisa la contraseña de una cuenta bloqueada). Si saliera solo con la correcta, quien adivina sabría que acertó y el bloqueo dejaría de proteger (lo señaló Claude).
- porqué: el dueño de la cuenta necesita saber cuánto tiempo esperar; con esto se acepta que esos avisos solo aparecen con cuentas que existen (OWASP pediría un mensaje genérico, opción descartada).
- Claude eligió (sin aprobar):
  - «Demasiados intentos» necesita el motivo nuevo `TooManyAttempts` en `RestrictionReason`, creado por `RejectPassword` (lote 4 de la propuesta).
  - por lo mismo, se quedan igual el aviso de cuenta cerrada (`SanctionBannedMessage`) y el bloqueo del segundo factor con sus minutos (`TwoFactorAccountLockedFormat`).
- descartado: las opciones B (mismo mensaje que la contraseña incorrecta) y C (bloquear también usuarios inexistentes) de la primera versión de la propuesta.
- dónde vive: `bastion2.0/context/revision-mensajes/propuesta-mensajes.md`; nada aplicado en el código.
