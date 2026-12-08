---
tipo: decision
id: D-212a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: interfaz
---
# D-212a · El archivo de español tiene todas las claves aunque se lean igual
- sobre: grupos Moderate «Resource is overridden with identical value» (26) y «Resource is not overridden in specific culture» (4) del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-04): `Strings.es-MX.resx` tiene todas las claves de `Strings.resx`. Se agregan `AppName`, `AppVersionFormat`, `LanguageNameEnglish` y `LanguageNameSpanish` con el mismo valor, y se quedan los 26 textos repetidos («Chat», «Ranking», «VS», `×`, formatos con `{0}`…). Esos 30 entran a la línea base de Qodana Cloud como «identical value».
- porqué: un texto que se lee igual en los dos idiomas siempre dispara uno de los dos avisos. Conviene que siga activo el de «falta en es-MX» (es un aviso de nivel más alto), porque así un texto nuevo sin traducción se nota en lugar de perderse entre los que faltaban a propósito.
- Claude eligió (sin aprobar): quitar de `TestStrings.GetResourceSet_SpanishCulture_TranslatesEveryKey` la lista `_neutralOnlyKeys`, que excluía esas 4 claves; ahora la prueba exige todas. La lista la escribió José (commit 48ff0ca) y no lo ha visto.
- descartado: borrar los 26 repetidos de es-MX y dejar que usen el inglés; dejar todo en la línea base.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: rama `qodana-full-moderate`, sin PR todavía.
