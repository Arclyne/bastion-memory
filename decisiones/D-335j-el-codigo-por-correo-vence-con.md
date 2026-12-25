---
tipo: decision
id: D-335j
fecha: 2026-12-24
autor: jose
estado: vigente
tema: seguridad
---
# D-335j · El código por correo vence con su paso y no lleva columna nueva
- Jose decidió (2026-12-24, «Acepto lo recomendado» sobre `bastion2.0/context/revision-codigo-correo/revision-propuesta-2026-12-24.md`, pregunta 6 y decisión nueva 1, opción A en las dos):
  - el código vence con el paso (`ExpiresAt` del paso, CU-01 RN-09) y usa el propósito nuevo `EMAIL_CODE` de `VerificationCode`;
  - se une al paso sin columna nueva: hay un paso y un código de correo pendientes por cuenta (`UX_VerificationCode_Current`), y todo lo que cierra un paso invalida el código;
  - se acepta un caso raro: si otro inicio de sesión de la misma cuenta abre un paso mientras se guarda el código del anterior, ese código sirve con el paso nuevo hasta que venza el viejo. No da nada a un atacante: misma cuenta, contraseña ya pasada y mismo buzón. La propuesta corrige su «nunca».
- descartado: cinco minutos desde el envío alargando el paso (pregunta 6, opción B); columna `TwoFactorStepId` (las pruebas unitarias no pueden poner el número del paso sin reflexión o sin base real); unir por `ExpiresAt` igual (se guarda al segundo).
- dónde vive: sin código ([[T-100j-usar-y-quitar-el-segundo-factor|T-100j]]).
