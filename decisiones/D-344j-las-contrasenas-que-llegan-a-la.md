---
tipo: decision
id: D-344j
fecha: 2026-12-29
autor: jose
estado: vigente
tema: seguridad
---
# D-344j · Las contraseñas que llegan a la vez se cuentan una por una
- Jose decidió (2026-12-29, lote 7 del inicio de sesión):
  - el servidor aparta la fila de la cuenta, la vuelve a leer y ahí cuenta el fallo; las que llegan después de que empieza el bloqueo ya no se prueban;
  - si el bloqueo empieza por la contraseña en Ajustes, se cierran todas las sesiones y el juego vuelve al inicio; si la cuenta ya estaba bloqueada desde fuera, Ajustes solo avisa y el jugador sigue dentro;
  - si dos peticiones chocan, el servidor lo intenta una vez más después de una espera corta.
- porqué: con 20 contraseñas a la vez, el atacante alcanzaba a probar las 20 y la cuenta no se bloqueaba. Ahora prueba tres.
- queda fuera: una entrada con la contraseña anterior en el mismo instante en que se cambia puede dejar su sesión abierta.
- dónde vive: PR Arclyne/bastion#122, fusionado el 2027-01-02. Detalle en `bastion2.0/context/revision-inicio-de-sesion/09-lote-7-codigo.md`.
