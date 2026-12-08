---
tipo: decision
id: D-242a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: revision
---
# D-242a · La vigencia del segundo factor va con las de los códigos
- sobre: revisión de clases que hacen poco (grupo G), `VerificationCodePolicy`, CU-05, CU-06
- Angel decidió (2026-12-04): `VerificationPolicy.TwoFactorLifetime` pasa a `VerificationCodePolicy.TwoFactorValidity` (5 minutos), junto a `RegistrationValidity` y `ResendInterval`. Se borra `VerificationPolicy`, que solo tenía ese valor y una llamada en `TwoFactorVerifier.Start`.
- porqué: los dos valores dicen cuánto dura una fila de `VerificationCode`, una para el registro y otra para el segundo factor, así que van en la misma política. `TestTwoFactorVerifier.Start_TwoFactorAccount_ExpiresInFiveMinutes` ya cubre el valor.
- se quedan (Angel pidió solo G1 tras ver la recomendación): juntar `FriendCodeGenerator` y `RoomCodeGenerator` (ahorra poco y complica la inyección), y absorber `FriendCodeLookup`, `FriendCodeDraw`, `PlayerSearch` y las políticas de una constante como `MatchDrawPolicy` o `TermsOfUse`, porque tienen reglas propias o nombran una regla distinta del juego. Después, `FriendCodeLookup`, `FriendCodeDraw` y `PlayerSearch` se juntaron en D-244a.
- dónde vive: rama `verification-code-policy`, commit 971445e, fusionado en main con el PR #82 (2026-12-04), sobre main 8a01eed (PR #80). Compila con 0 avisos y pasan las 535 pruebas del dominio y las 779 del servidor.
