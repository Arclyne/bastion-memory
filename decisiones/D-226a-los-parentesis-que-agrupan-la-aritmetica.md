---
tipo: decision
id: D-226a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-226a · Los paréntesis que agrupan la aritmética se quedan
- sobre: E-36; grupo Low «Remove redundant parentheses» (62) del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-04): los paréntesis que agrupan `*` y `/` dentro de `+` y `-` se quedan (`CardWidth - (CardPaddingX * HorizontalSideCount)`). `.editorconfig` le dice a ReSharper que en la aritmética aclaran: `resharper_csharp_parentheses_non_obvious_operations = arithmetic, shift, bitwise` y `resharper_csharp_parentheses_redundancy_style = remove_if_not_clarifies_precedence`.
- porqué: ayudan a leer las medidas de las pantallas, y es lo que pide la opción por omisión de .NET (`always_for_clarity`). El estándar no dice nada (E-36 solo habla de espacios). La regla no se apaga: los paréntesis que no aclaran nada, como `return (x);`, se siguen marcando.
- descartado: quitar los 62; dejarlos solo en la línea base.
- dónde vive: `.editorconfig` de Arclyne/bastion, rama `qodana-full-moderate` (PR #76). Comprobado en Qodana (corrida manual del 2026-12-04 sobre la rama): de 62 quedaron 3, todos en `Base32Encoder`, porque nombrar solo `arithmetic` reemplazó los valores por omisión de ReSharper (`shift` y `bitwise`); se agregaron en el commit fc04014. Falta confirmar en el análisis del PR que ya no queda ninguno.
