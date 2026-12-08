---
tipo: decision
id: D-215a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-215a · Los Add del registro de servicios devuelven la colección y los skins que nadie guarda no
- sobre: grupo Moderate «Method return value is never used (non-private accessibility)» del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-04):
  - Los 7 `Add…` de `AdaptersRegistration` y `ServiceRegistration` siguen devolviendo `IServiceCollection`, y `EnumColumnMapping.HasUpperSnakeCaseConversion` sigue devolviendo el `PropertyBuilder`. Entran a la línea base de Qodana Cloud.
  - `ButtonSkin.CreateAndAttach` y `PickerSkin.CreateAndAttach` pasan a `void`: ninguna de sus 93 llamadas usa el skin devuelto. `FieldSkin.CreateAndAttach` sigue devolviéndolo porque `TextField` y `PasswordField` lo guardan para mostrar el error (`HasError`).
- porqué: los métodos de registro y de configuración de EF siguen la convención de .NET de devolver el mismo objeto para encadenar llamadas. Angel preguntó por qué dejar returns que nadie usa; Claude había recomendado dejar también los skins para que los tres tuvieran la misma forma, lo revisó, vio que solo `FieldSkin` necesita el return y cambió su recomendación.
- descartado: volver `void` los `Add…`; dejar los skins como estaban.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: rama `qodana-full-moderate`, sin PR todavía.
