---
tipo: decision
id: D-100j
fecha: 2026-11-27
autor: jose
estado: vigente
tema: seguridad
---
# D-100j · Ajustes del segundo factor registra solo la IP
- Jose decidió (2026-11-27): las operaciones de `ITwoFactorService` no reciben `ClientDevice`. Activar y desactivar escriben en `AccessLog` solo la IP, como el resto de esa tabla.
- porqué:
  - La prueba en vivo mostró que `AccessLog` solo tiene `IpAddress`. La huella y la versión del cliente solo se guardan en `Session`.
  - Por eso el dispositivo que se había agregado a Ajustes no llegaba a ninguna tabla. José dijo «Quítalo del contrato».
- descartado: agregar columnas de dispositivo a `AccessLog`, porque requiere otro script y cambiar la CRUD.
- dónde vive: `ITwoFactorService` en el PR Arclyne/bastion#42. Las operaciones de inicio de sesión (`LogIn`, `CompleteLogIn` y `AbandonLogIn`) siguen recibiendo `ClientDevice`, como `LogIn` en main. `CompleteLogIn` lo guarda en la `Session` que abre.
