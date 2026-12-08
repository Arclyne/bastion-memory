---
tipo: decision
id: D-214a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-214a · Las entidades de EF conservan su private set y la configuración se vuelve init
- sobre: D-199a, D-017j; grupos Moderate «Auto-property can be made get-only» (16) y «Property can be made init-only» (14) del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-04):
  - Las 16 propiedades de entidades de EF que solo se asignan en el constructor (`Match`, `Move`, `VerificationCode`, `FriendRequest`, `Message`, `Sanction`, `Session`) conservan su `private set` y entran a la línea base de Qodana Cloud. Con `{ get; }`, EF necesitaría configurar el campo de respaldo de cada una, y la entidad quedaría con propiedades distintas entre sí.
  - Las 9 propiedades de `MailSettings`, la de `ProfilePhotoSettings` y `FakeLanguagePreferenceStore.ReadFailure` pasan a `{ get; init; }`: se llenan una vez y no deben cambiar después. Siguen recibiendo su valor por omisión en el constructor (D-017j).
- porqué: el lector de configuración de .NET llena propiedades `init`. Claude lo comprobó con un programa aparte que lee una sección con `Get<T>()` sobre una clase con `init` y valores por omisión en el constructor; no se probó arrancando el servidor.
- descartado: volver `{ get; }` las propiedades de las entidades; dejar `set` en la configuración.
- código: compila con 0 avisos y pasan las 2,317 pruebas. Falta arrancar el servidor y comprobar que lee `Mail` y `ProfilePhotos` de `appsettings`.
- dónde vive: rama `qodana-full-moderate`, sin PR todavía.
