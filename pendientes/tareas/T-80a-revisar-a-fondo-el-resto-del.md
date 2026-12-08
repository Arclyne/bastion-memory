---
tipo: tarea
id: T-80a
fecha: 2026-12-03
autor: angel
estado: pendiente
grupo: proyecto
---
# T-80a · Revisar a fondo el resto del informe de Qodana
- hecho cuando: se revisó a fondo lo que queda del informe de Qodana del 2026-12-03 (resultado en la carpeta temporal `qodana_output` del Mac; se pierde al reiniciar, volver a correrlo desde Rider) y cada grupo quedó corregido, suprimido o descartado con su porqué.
- grupos (lectura rápida de Claude, sin aprobar):
  - 66 MustUseReturnValue en pruebas, casi todos `Record.Exception(...)` sin usar (TestLoginService, TestTwoFactorVerifier, TestAccountRegistrationService…): ver si alguna prueba debía revisar la excepción.
  - 4 NotOverriddenInSpecificCulture: `AppName`, `AppVersionFormat`, `LanguageNameEnglish`, `LanguageNameSpanish` sin es-MX; parece intencional.
  - 80 LocalizableElement (mensajes de excepción), 54 ConvertTypeCheckPatternToNullCheck (estilo).
  - 11 constructores privados y 17 `private set` "sin usar" en Domain (EF Core).
  - 15 condiciones siempre falsas por nullable (`value is null` en ViewModels), 6 SuspiciousTypeConversion (cast WCF a ICommunicationObject, falso positivo), 3 AccessToDisposedClosure, usings y parámetros sin usar.
  - 2,972 sugerencias de estilo no activadas.
- bloqueada por:
