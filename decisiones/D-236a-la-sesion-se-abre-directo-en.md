---
tipo: decision
id: D-236a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: revision
---
# D-236a · La sesión se abre directo en el login y el invitado
- sobre: revisión de clases que solo pasan la llamada (grupo D), D-161a, D-165a, CU-03
- Angel decidió (2026-12-04): `LoginService` y `GuestEntryService` crean la sesión con `new Session(cuenta, token.TokenHash, attempt.OccurredAt, attempt.Connection)`. Se borran `SessionFactory` y `TestSessionFactory`; sus pruebas del hash, la hora y la IP pasan a `TestLoginService` y revisan la sesión guardada.
- porqué: José creó `SessionFactory` en el modo invitado (f412b43) porque abrir una sesión eran dos pasos (`SessionTicket` + `Session`) por el límite de 3 parámetros, y el login y el invitado los repetían. Con D-161a y sin `SessionTicket` (563c27c) solo envolvía una llamada al constructor.
- Claude eligió (sin aprobar): no se movió la prueba de la cuenta de la sesión, porque los fakes no asignan id a las cuentas y la prueba pasaría con 0 = 0. Se quitó el `using` de `Sessions` que ya no se usa en los dos servicios.
- dónde vive: rama `verify-session-directly`, commit 982f3de, fusionado en main con el PR #80 (2026-12-04), encima de D-235a. Compila con 0 avisos y pasan las 2,323 pruebas.
