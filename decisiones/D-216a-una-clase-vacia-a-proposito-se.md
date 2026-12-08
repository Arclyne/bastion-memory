---
tipo: decision
id: D-216a
fecha: 2026-12-04
autor: angel
estado: vigente
tema: estandar
---
# D-216a · Una clase vacía a propósito se declara con punto y coma
- sobre: E-37; grupo Moderate «Redundant type declaration body» del análisis completo de Qodana (main 1ada119)
- Angel decidió (2026-12-04): las 9 clases vacías a propósito se declaran sin cuerpo, con `;` (C# 12): 7 fallas de `Bastion.Contracts` (`InvalidCredentialsFault`, `InvalidSessionFault`, `IllegalMoveFault`…), `MatchTakenOverNotification` y `GlobalCultureCollectionDefinition` de las pruebas.
- porqué: su tipo, o su atributo, es todo lo que dicen; con `;` se ve de inmediato que la clase está vacía a propósito. E-37 pide llaves Allman cuando hay llaves, pero no obliga a tenerlas.
- descartado: dejar las llaves vacías para que todas las clases se vean iguales.
- código: compila con 0 avisos y pasan las 2,317 pruebas.
- dónde vive: rama `qodana-full-moderate`, sin PR todavía.
