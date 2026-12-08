---
tipo: decision
id: D-205a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-205a · Los High sueltos del análisis completo de Qodana
- sobre: D-178a, D-199a, D-200a, 3.4.1; los 19 hallazgos High sueltos (14 reglas) del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-03):
  - Se quedan: los 4 textos sin traducción a es-MX (`AppName`, `AppVersionFormat`, `LanguageNameEnglish`, `LanguageNameSpanish`; iguales en los dos idiomas a propósito); `MatchGate.HasPendingClosure` fuera del `lock` (`MatchClosureStore` sincroniza por dentro); las 3 lambdas que usan un certificado con `using` (corren antes de liberarlo); `AddChild` en el constructor de `DialogCard` (ninguna hija lo sobrescribe); `AddSingleton<IVerificationEmailSender>`, `SingleFaceIndex`, las tuplas `(bool, bool)` (3.4.1), `BannedWord` sin constructor público (catálogo que crea EF) y el `HashSet` con comparador (la expresión de colección con `with` es de C# 15).
  - Se cambia: `Func<VerificationCode>` en la única prueba de constructor que usaba `Action` (las otras 41 usan `Func<T>`), `Anchor.BottomRight` sin calificar en `ViewFactory`, y se quitan `FakeRoomInvitationClient.DeclinedHostNicknames` y `FakeRoomNotifier.ClosedRooms` (nadie los lee).
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: PR Arclyne/bastion#74 (rama `qodana-full-high`), abierto el 2026-12-03.
