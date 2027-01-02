---
tipo: tarea
id: T-206j
fecha: 2026-12-25
autor: jose
estado: pendiente
grupo: construir
---
# T-206j · Huecos 2: limitar los intentos contra el código de la app
- origen: segunda revisión de huecos (`bastion2.0/context/revision-huecos-2/casos/21-cuenta-concurrencia.md`, H3 y N2); un agente lo encontró y Fable lo confirmó leyendo main 42f324ec; no se probó en el juego.
- gravedad: alta, poco probable (exige la contraseña)
- qué pasa: cada primer paso correcto abre un paso con 3 intentos e invalida el anterior; solo agotar los 3 cuenta para el bloqueo y escribe la bitácora de accesos. Con 2 intentos por paso nunca hay bloqueo ni fila en `AccessLog`, y no hay límite de inicios de sesión. Estimado (sin medir): 50 % de acierto en 6 a 11 horas de intentos automáticos. Además, cada intento tumba el paso del dueño, que lee «Se acabó el tiempo. Empieza de nuevo.», y un primer paso correcto no deja rastro en `AccessLog`.
- qué piden: CU-01 RN-09; la intención de D-099j.
- propuesta: según [[D-342j-los-codigos-equivocados-del-segundo-factor|D-342j]]; además, anotar en `AccessLog` el primer paso correcto.
- código (desde `bastion/src/`): `Bastion.Server.Application/Accounts/Login/LoginService.cs:198-204`; `Accounts/TwoFactor/TwoFactorVerifier.cs:45-60, 141-158`; `Bastion.Server.Adapters/.../TotpTwoFactorProvider.cs:16-17, 104-106`.
- relacionado: [[T-115j-huecos-frenar-el-bloqueo-de-una|T-115j]] y [[Q-28j-huecos-que-hacer-con-el-bloqueo|Q-28j]] (bloquear la cuenta de otro).
- también desde Ajustes (segunda revisión, caso 24, confirmado por Fable, alta, muy raro): «Desactivar» pide la contraseña y abre un paso nuevo con 3 intentos que invalida el anterior; con la sesión abierta y la contraseña se puede repetir sin límite (`TwoFactorSettingsService.cs:93-108`). El arreglo debe ir en `TwoFactorVerifier.Start`, no solo en el inicio de sesión.
- en el PR #120 (segunda revisión, caso 27, rama del PR #120, confirmado por Fable): con la contraseña se puede pedir un correo por minuto a la cuenta, sin tope por hora (descartado en D-333j), y cada uno le dice al dueño que cambie su contraseña; cada inicio de sesión nuevo invalida el paso y el código por correo del dueño (`wt-correo/src/.../TwoFactorVerifier.cs:63-64, 237-245`). D-342j tendría que contar también los fallos del correo.
- avance (2026-12-30, cotejado leyendo el código): resuelto en parte en el PR Arclyne/bastion#121, fusionado el 2027-01-02: los códigos equivocados se cuentan en la cuenta ([[D-342j-los-codigos-equivocados-del-segundo-factor|D-342j]], script 23). Falta: anotar en `AccessLog` la contraseña correcta cuando falta el código (pide un script; es el ejercicio final de la guía de inicio de sesión).
- hecho cuando: los códigos fallidos de varios pasos seguidos llevan al bloqueo
- bloqueada por: nada
