---
tipo: decision
id: D-107j
fecha: 2026-11-28
autor: jose
estado: vigente
tema: interfaz
---
# D-107j · Los textos solo usan caracteres que dibuja la fuente
- Jose decidió (2026-11-28):
  - Los textos de `Strings.resx` y `Strings.es-MX.resx` solo usan ASCII y Latin-1 (U+0020 a U+007E y U+00A0 a U+00FF). En lugar de «…» van tres puntos, y en inglés van comillas rectas en lugar de curvas.
  - La prueba `TestStrings.GetResourceSet_AnyLanguage_UsesOnlyFontCharacters` falla si un texto sale de ese rango.
- porqué: la fuente se genera al arrancar con el rango por omisión de Gum, y lo que queda fuera no se dibuja. «Buscando rival…» salía sin puntos y la raya «—» del ranking no aparecía (se vio en vivo el 2026-11-27).
- descartado: no se discutió ampliar el rango de la fuente.
- dónde vive: PR Arclyne/bastion#43. Son 11 textos, entre ellos `TwoFactorVerifyButtonBusy`, que llegó con el PR #42.
