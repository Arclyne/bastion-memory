---
tipo: decision
id: D-247a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: revision
---
# D-247a · La restricción por cuenta bloqueada la arma AccountRestrictedException
- sobre: revisión de clases estáticas de un solo método (grupo H), `Bastion.Server.Application/Accounts`, CU-01, CU-04, CU-05, CU-06
- Angel decidió (2026-12-04): `LockRestrictionFactory.Create(account, now)` pasa a `AccountRestrictedException.ForLockedAccount(account, now)` y se borra `LockRestrictionFactory`. Cambian las 8 llamadas de `LoginService`, `PasswordChangeService`, `TwoFactorSettingsService` y `TwoFactorVerifier`.
- porqué: la clase solo construía esa excepción con los minutos de bloqueo de la cuenta; no tenía constantes ni regla propia. El sufijo Factory está permitido (E-31), pero eso permite el nombre, no justifica la clase.
- se quedan (Angel eligió las 3 claras tras ver la recomendación, revisada con Fable): de las 33 clases estáticas de un solo método, 30. Las políticas del dominio (`PasswordPolicy`, `PawnMovePolicy`, `HeadToHeadPolicy`, etc.) y los algoritmos (`Base32Encoder`, `JpegOrientationReader`, `PhotoSquareSampler`) son reglas con nombre y constantes propias; `Palette`, `ChatPolicy`, `LockoutPolicy`, `MatchClockPolicy` y `VerificationCodePolicy` en realidad exponen constantes o propiedades; `CallerAddress` y `ServiceFailureTranslator` son puntos únicos compartidos; los textos del cliente forman familias por concepto. Las más débiles, `BadgeText`, `UiThread` y `OneWayCall`, se quedan porque su único dueño haría que los ViewModels dependan de controles o crearía un cajón. Se descartaron por ahora pasar `RoomChip` a control `Panel` y renombrar `ChatWordFilter` a `BannedWordFilter`.
- dónde vive: rama `player-directory`, commit eb146ed en el Mac, fusionado en main con el PR #85 (2026-12-04, 6a82b78).
