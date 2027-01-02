---
tipo: pregunta
id: Q-26j
fecha: 2026-12-24
autor: jose
estado: contestada por D-405a
grupo: estandar
---
# Q-26j · Los Send del código por correo y la regla de nombres
- **Contestada** (2027-01-02): los nombres `Send…` del código por correo se quedan ([[D-405a-los-nombres-send-del-codigo-por|D-405a]]). El archivo se borra con la [[T-304j-angel-quitar-los-enlaces-a-cuatro|T-304j]].
- sobre: [[D-337j-los-nombres-del-codigo-por-correo|D-337j]] (nombres del código por correo, [[T-100j-usar-y-quitar-el-segundo-factor|T-100j]]).
- qué hay que decidir: si `TwoFactorVerifier.SendEmailCode`, `IAccountService.SendLoginEmailCode`, `ITwoFactorService.SendRemovalEmailCode` y la cadena `EmailCodeNotSentReason` → `EmailCodeNotSentFault` → `EmailCodeNotSentException` cumplen [[D-315a-los-nombres-del-codigo-no-dicen|D-315a]], que prohíbe los `Send…` de algo que el jugador no envía.
- qué se sabe: quien envía el correo es el juego; el registro conserva `SendVerificationCode`, `ResendVerificationCode`, `RecordVerificationSent` y `VerificationCodeDelivery.NotSent`, que el repaso de nombres no marcó. La alternativa era el verbo `Issue` (`IssueLoginEmailCode`), que el proyecto usa en `IssuedVerification`.
- para Angel: la regla es suya. Jose aceptó dejar `Send…` hasta que Angel lo confirme.
- actualización (segunda revisión, caso 30, rama del PR #120, confirmado por Fable): el lote 3 ya está hecho en la rama con los nombres `Send…`; esta pregunta ya no lo bloquea, solo queda un posible renombrado antes de unir el PR.
- bloquea: el lote 3 del código por correo.
