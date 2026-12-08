---
tipo: decision
id: D-202a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-202a · La compilación marca los using sobrantes
- sobre: E-57, D-168a; grupo High «Redundant using directive» del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-03): se borran los using sobrantes y la compilación los marca desde ahora: `dotnet_diagnostic.IDE0005.severity = warning` en `.editorconfig` y `GenerateDocumentationFile` en `true` en `Directory.Build.props` (IDE0005 solo corre al compilar con esa opción).
- porqué: Qodana marcó 12; sin la regla en la compilación vuelven a aparecer y solo los ve Qodana. Con la opción encendida no sale ningún aviso de documentación, porque CS1591 sigue apagado salvo en las interfaces `I*Service`.
- código: se borraron 14 using; la compilación encontró 2 más que dejaron los cambios de esta misma tanda (un alias en `MatchHistoryTranslator` y `using System` en `PrivateRoomSampleFactory`). Compila con 0 avisos y pasan las 2,317 pruebas. Efecto secundario: cada proyecto deja un `.xml` de documentación en `bin/`.
- descartado: solo borrar los 12.
- dónde vive: PR Arclyne/bastion#74 (rama `qodana-full-high`), abierto el 2026-12-03.
