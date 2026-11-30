---
tipo: decision
id: D-140a
fecha: 2026-11-30
autor: angel
estado: vigente
tema: alcance
---
# D-140a · Se recortan Block, Appeal y las columnas sin uso de la base de datos
- Angel decidió (2026-11-30, tarjeta del plan de recorte, opción «Tablas y columnas»): junto con `Mute` ([[D-139a-la-tabla-mute-se-recorta-de|D-139a]]) se quitan de la base:
  - tablas `Block` y `Appeal`, y los procedimientos `usp_Block_Apply`, `usp_Block_Delete` y `usp_Room_Close`;
  - columnas `Session.DeviceName` (DES-04), `VerificationCode.TargetEmail` con el propósito `EMAIL_CHANGE`, `Account.LastRecoverySentAt` y `Message.RoomId` con `FK_Message_Room` y los canales `ROOM`, `SPECTATORS` y `GLOBAL`;
  - las filas de prueba de `03` que usan lo anterior;
  - y se ajusta SAD R-09, que pedía conservar esas tablas.
- porqué: están fuera del alcance (D-119a, deseables DES-04 y DES-10, sin caso de uso de cambiar correo, recuperar contraseña, espectadores ni chat global) y ninguna parte del código las usa (main cfc35ae; el chat de sala vive en memoria).
- Claude eligió (sin aprobar): no tocar `BannedWord.Language`, `Account.DeletedAt`, el CHECK de `AccessLog.Result` ni `RESIGNATION`. Fable 5.2 revisó el plan y estuvo de acuerdo.
- descartado: recortar `Report`, `Sanction`, `ModerationLog` y `Account.Role`, porque los usa CU-27.
- dónde vive: PR Arclyne/bastion#52, rama `remove-out-of-scope`, fusionado en main a29e21b por Angel el 2026-11-30; falta probarlo y ajustar SAD R-09 (T-55a). Plan en el archivo del proyecto `plan-bd/recorte-base-de-datos.md`. José no lo ha visto.
