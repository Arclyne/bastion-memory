---
tipo: tarea
id: T-26j
fecha: 2026-11-27
autor: jose
estado: pendiente
grupo: construir
---
# T-26j · Pendientes menores del segundo factor
- estado con el PR #120 (segunda revisión, caso 30, rama del PR #120, confirmado por Fable): resuelta en parte; avisa al quitar, con la app o con el correo (`TwoFactorSettingsService.cs:208-227`); al activar no; la cuenta regresiva sigue sin hacerse (`LoginCodeViewModel.cs:39-41`).
- hecho cuando, cada punto construido o descartado con una decisión:
  - cuenta regresiva en la pantalla del código (hoy muestra la hora de vencimiento);
  - aviso por correo al activar o desactivar (CU-05 RN-06; no hay servicio de correo);
  - nombre de `ISessionTokenGenerator`, que también crea los tokens de verificación;
  - un solo token de verificación por cuenta (`UX_VerificationCode_Current`): entrar en otro equipo invalida el diálogo de Ajustes.
- más sobre la cuenta regresiva (segunda revisión, caso 35, confirmado por Fable, media, poco probable): «Tienes hasta las {0:t} para escribirlo.» muestra la hora del servidor convertida a la local; con el reloj del equipo 3 minutos desfasado ya engaña, porque el plazo es de 5 (`LoginCodeViewModel.cs:39-41`). Una cuenta regresiva basada en la duración que manda el servidor lo resuelve.
- el aviso al activar (segunda revisión, caso 29, rama del PR #120, confirmado por Fable): con el PR ya hay servicio de correo, así que la razón para no avisar al activar ya no vale; CU-05 RN-06 lo pide (`TwoFactorSettingsService.cs:73-82`).
- avance (2026-12-31, cotejado leyendo el código): en el PR Arclyne/bastion#126, fusionado el 2027-01-02, llega el aviso por correo al activar. Falta que entrar en otro equipo no invalide el diálogo de Ajustes.
- bloqueada por: decisiones de José.
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#122, fusionado el 2027-01-02: cuenta regresiva en la pantalla del código y aviso por correo al desactivar (#120). Falta: el aviso al activar y que entrar en otro equipo no invalide el diálogo de Ajustes.
