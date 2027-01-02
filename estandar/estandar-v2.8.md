---
tipo: fuente
verificado: 2027-01-02 (PDF v2.8 del 2026-12-04, md5 64838fd3c99ffe938dfd293eaee6dfa1; las 105 reglas comparadas con su LaTeX)
---
# Estándar de Codificación C# v2.8 (versión final)

> **Es la versión final y no se modifica** ([[D-404j-el-estandar-v2-8-es-la|D-404j]]). No se corrige, no se le agregan reglas y no se cambia su texto: ni en el PDF, ni en su LaTeX, ni en este vault. Si el código no coincide con el estándar, cambia el código.

- qué es: el estándar de codificación del equipo para Bastión. 14 secciones y 105 reglas. Autores: Angel Gabriel Aguilar Hernández y José Eduardo Prior Hernández.
- vigente: sí, y es la última versión. Reemplaza a la [[estandar-v2.4]].
- original: `estandar/Estandar v2.8.pdf`, 93 páginas, del 2026-12-04. Es la referencia; si una nota del vault dice otra cosa, vale el PDF.
- texto en el vault: `estandar/texto/`, una nota por sección, sacado del PDF con `pdftotext -layout` y sin ningún cambio.
- reglas: [[reglas]] (E-01 a E-105), una línea por regla con su sección.
- cómo aplicarlo: los acuerdos del equipo y las desviaciones son decisiones con `tema: estandar` (`python3 herramientas/ver.py decisiones estandar`). Nunca se escriben dentro del estándar.
- dudas de lectura: `nuevo.py pregunta` con el grupo `estandar`. La respuesta queda como decisión.
- en GitHub: el repositorio `poijn23/tecnolgiaJuego_Estandar` todavía no tiene la v2.8. Su `main` sigue en la v2.2. El LaTeX está solo en la computadora de José.
- rúbricas: no están en el vault (Q-01a).

## Qué cambió respecto a la v2.4 que tenía el vault
- Las 93 reglas de antes conservan su sección y su E-NN.
- Hay 12 reglas nuevas: 2.1.5, 2.1.6, 2.2.4, 2.6.4, 2.14.4, 3.2.2, 5.3.2, 9.4.3, 9.4.4, 9.6.2, 9.7.2 y 9.7.3 (E-94 a E-105).
- Los acuerdos de diciembre de Angel que solo estaban en el texto del vault (D-161a, D-170a, D-175a, D-178a a D-188a y D-246a) ya vienen en la v2.8, con otra redacción.
- 1.3.1: los textos que ve el jugador van en el archivo de recursos, con una traducción por idioma. Antes pedía en inglés cualquier cadena visible.
- 2.2.3: la excepción de `Try…` es solo para los métodos de .NET.
- 10.3.1: la excepción es la de la frontera de red, no la que reescribió la D-268j.
