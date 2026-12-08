---
tipo: decision
id: D-154a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: reglas
---
# D-154a · Una sanción vencida deja de contar como activa y su levantamiento se anota
- Angel decidió (2026-11-30): al levantarse una suspensión vencida, la sanción debe dejar de verse activa en la base y el levantamiento debe anotarse en el registro de moderación. Va en el mismo PR que D-153a.
- porqué: en la prueba del strike 2, la suspensión de luis_quo venció y el servidor le reactivó la cuenta al entrar, pero la sanción siguió con `IsActive = 1` y `ModerationLog` no tuvo nada del levantamiento.
- Claude eligió (sin aprobar):
  - «Vencida» se calcula en la base, sin escribir nada. El script `17_track_ended_sanctions.sql` redefine la columna calculada `Sanction.IsActive` para que mire `RevokedAt` y también `EndedAt`. Así se corrige cualquier sanción que ya terminó, incluso los silencios de chat, que no tienen paso de levantamiento. Fable 5.2 lo recomendó como asesor.
  - Al entrar después de que venció la suspensión, `LoginService` anota `SUSPENSION_LIFTED` en `ModerationLog`, sin moderador (lo hizo el servidor). El detalle lleva la sanción y cuándo terminó. Se guarda junto con la reactivación de la cuenta. El script 17 agrega ese valor a `CK_ModerationLog_Action`.
  - Se revisó si algo contaba mal las sanciones activas: nada en el código lee `IsActive`. El siguiente strike cuenta todas las sanciones recibidas, y el silencio de chat y el inicio de sesión usan la fecha de fin. Por eso nada contaba mal antes de este cambio.
- descartado: llenar `RevokedAt` al vencer, porque significa una revocación manual (apelación o reemplazo), está ligado a `CK_Sanction_Replacement` y al filtro de `IX_Sanction_Account`, y no cubriría los silencios de chat.
- dónde vive: PR Arclyne/bastion#59 (rama `room-host-handover`), fusionado en main a295e34 el 2026-11-30. El script 17 no se ha corrido contra SQL Server.
