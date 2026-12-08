---
tipo: decision
id: D-196a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-196a · Qodana no valida el manifiesto de Windows ni el ECDSA de las pruebas
- sobre: D-195a, D-167a; grupo Critical del análisis completo de Qodana (main 1ada119, 886 hallazgos, perfil `qodana.recommended`)
- Angel decidió (2026-12-03): dos exclusiones acotadas en `qodana.yaml`, cada una con su razón escrita al lado:
  - `XmlHighlighting` solo en `src/Bastion.Client/app.manifest` (9 hallazgos: «URI is not registered», «Element assembly must be declared», «Cannot resolve symbol 'assemblyIdentity'»). El manifiesto de la plantilla de MonoGame mezcla esquemas de Microsoft que el validador no tiene registrados; declara `dpiAware` para que el juego no se vea borroso en Windows. La regla sigue en los demás XML.
  - `CsharpUsingCryptographyClassECDSA` solo en `tests/` (1 hallazgo: `TestThumbprintX509CertificateValidator.cs`, certificado autofirmado de prueba en memoria). Sigue revisando `src/`.
- porqué: los dos son falsos positivos fuera del código de producción; apagar las reglas completas perdería los casos reales (D-195a punto 8). Ninguna regla del estándar cubre el manifiesto ni la criptografía.
- Claude eligió (sin aprobar): los comentarios del YAML en inglés (E-01). El id `XmlHighlighting` se comprobó en Rider; el de ECDSA se tomó del nombre que muestra Qodana y no se pudo confirmar en la documentación: se confirma cuando el análisis completo en main deje de marcarlo.
- descartado: dejar los 10 hallazgos en cada análisis; borrar el manifiesto (se pierde el escalado nítido); cambiar a `RSA.Create` (probablemente solo cambia la regla que lo marca).
- dónde vive: `qodana.yaml` de Arclyne/bastion, PR Arclyne/bastion#74 (rama `qodana-full-high`), abierto el 2026-12-03.
