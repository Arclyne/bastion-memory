---
tipo: pregunta
id: Q-39j
fecha: 2026-12-25
autor: jose
estado: abierta
grupo: proyecto
---
# Q-39j · Huecos 2: cómo contar los códigos fallidos de la app entre pasos
Qué hay que decidir: quien sabe la contraseña puede adivinar el código de la app porque cada inicio de sesión abre un paso nuevo con intentos nuevos, y solo agotar los 3 intentos de un paso cuenta para el bloqueo (D-099j). Con 2 intentos por paso nunca hay bloqueo ([[T-206j-huecos-2-limitar-los-intentos-contra|T-206j]]). ¿Cómo se cuentan?
- A. Los fallos pasan al paso nuevo: al abrir un paso, hereda los intentos fallidos del que invalidó, así que 3 códigos malos en total cuentan como un fallo de inicio de sesión. Respeta D-099j y no facilita bloquear al dueño más que hoy.
- B. Cada código equivocado cuenta como un fallo de inicio de sesión para el bloqueo escalonado. Más simple, pero permite bloquear la cuenta más rápido (ver [[Q-28j-huecos-que-hacer-con-el-bloqueo|Q-28j]]).
- C. Limitar los primeros pasos por cuenta (por ejemplo, unos pocos por hora) sin cambiar el conteo.

- D. Contar los códigos fallidos por cuenta en una ventana de tiempo, sea cual sea el estado del paso, hasta que se acepte un código; cada 3 fallidos en esa ventana cuentan como un fallo de inicio de sesión. Respeta D-099j y no se evade cancelando.

Recomendación de Claude (sin aprobar): D. Antes era A, pero Fable mostró al revisar el plan que A se evade: «Cancelar» en el inicio de sesión y en «Desactivar» invalida el paso antes de abrir otro, y el paso nuevo ya no encuentra de quién heredar (`TwoFactorVerifier.cs:45-59`; `VerificationCodeRepository.cs:40-48`). Con el PR #120 los intentos viven en la fila del paso (D-334j), así que el conteo por cuenta necesita un dato propio (script 23, después del 22).

Qué se sabe (segunda revisión de huecos, caso 21, confirmado por Fable leyendo main 42f324ec): `LoginService.cs:198-204` y `TwoFactorVerifier.cs:45-59, 141-158`; código de 6 dígitos con ±1 paso (`TotpTwoFactorProvider.cs:16-17, 104-106`); estimado 50 % de acierto en 6 a 11 horas de intentos automáticos, sin medir. CU-01 RN-09 pide tres intentos con un código vigente.

Ampliación (caso 24): lo mismo pasa al desactivar desde Ajustes; la opción A lo cubre si se aplica al abrir cualquier paso, la C solo si también limita los pasos de Ajustes.

Bloquea: T-206j.
