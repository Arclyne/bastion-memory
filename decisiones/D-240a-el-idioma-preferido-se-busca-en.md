---
tipo: decision
id: D-240a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: revision
---
# D-240a · El idioma preferido se busca en LanguageCatalog
- sobre: revisión de clases que hacen poco (grupo F), `LanguageCatalog`, CU-01
- Angel decidió (2026-12-04): `PreferredLanguageFinder.Find` pasa a `LanguageCatalog.FindPreferred(preferredLanguage)`, junto a `FindByCultureName` y `FindClosest`. Se borra `PreferredLanguageFinder`; `LoginViewModel` y `LoginCodeViewModel` llaman al método nuevo. `TestLanguageCatalog` suma 3 pruebas: vacío no encuentra idioma, `es-MX` da español y `es-ES` también cae en español.
- porqué: la clase solo revisaba que el idioma de la cuenta no viniera vacío y pasaba la búsqueda al catálogo. José la sacó de `LoginViewModel` en el segundo factor (d841326), cuando `LoginCodeViewModel` necesitó lo mismo; las búsquedas del catálogo ya vivían en `LanguageCatalog`.
- descartado: dejarla para el hilo «Detectar el idioma del sistema» (un método de `LanguageService` que busque y aplique), porque F solo cambia cómo se busca y ese hilo cambiaría qué se hace con el idioma encontrado; y dejarla como estaba.
- dónde vive: rama `verify-session-directly`, commit cf209b6, fusionado en main con el PR #80 (2026-12-04), encima de D-239a. Compila con 0 avisos y pasan las 1,012 pruebas del cliente.
