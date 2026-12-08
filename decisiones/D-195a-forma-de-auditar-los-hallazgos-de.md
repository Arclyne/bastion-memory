---
tipo: decision
id: D-195a
fecha: 2026-12-03
autor: angel
estado: vigente
tema: estandar
---
# D-195a · Forma de auditar los hallazgos de un analizador
- sobre: Qodana, Sonar, Roslyn, ReSharper; aplica a cualquier revisión de hallazgos del código
- Angel decidió (2026-12-03): los hallazgos se auditan así, no apagándolos ni yéndose por la vía fácil solo para que el reporte salga limpio:
  1. Se agrupan los hallazgos por regla y se muestra **un representante** de cada grupo: el código real de un caso, con archivo y línea.
  2. Se explica **el origen**: qué regla lo marca, qué pide y por qué el código está escrito así hoy (otra regla del estándar, una regla de José, una decisión anterior, una limitación de la herramienta).
  3. Se buscan **todos los casos en el código**, no solo los de los archivos que tocó el PR. Qodana en modo PR solo revisa archivos cambiados.
  4. Se contrasta con el estándar (`ver.py reglas`), con las reglas de José y con las decisiones del vault antes de proponer.
  5. Se dan **opciones con ejemplo de código** (antes y después), cada una con su costo, y **una recomendada** con su porqué.
  6. Decide Angel; Claude no aplica nada antes.
  7. Se decide **caso por caso** cuando el grupo no es homogéneo (así quedó invertir solo `FindNextStep` y dejar los otros 13).
  8. Una regla del IDE se deja en `suggestion` si ayuda a detectar algo, aunque no se corrijan todos sus casos. Solo pasa a `none` si contradice al estándar, y la razón se escribe junto a la línea del `.editorconfig` con su número de sección.
  9. Cada decisión queda en el vault con `nuevo.py`, y si cambia el texto del estándar se actualiza `estandar/texto/` y `estandar/reglas.md`.
  10. Un commit por decisión, con un mensaje que explica el cambio sin IDs del vault. Un PR por tanda para que no crezca; la siguiente tanda va en rama nueva.
  11. Antes de commit: compila con 0 avisos y pasan todas las pruebas.
- porqué: apagar una regla esconde el problema y pierde la razón del diseño. Ver el origen evita "arreglar" algo que otra regla pide a propósito (las guardas, los constructores explícitos, los `?:` en el `return`). Ver todo el código evita que el mismo hallazgo vuelva en el siguiente PR.
- lecciones de la revisión de los PR #69 a #73:
  - **Comprobar antes de afirmar.** Se dijo que la R-04 de José prohibía `?:` en un `return` y no lo dice; hay 17 casos en el código. Quedó como Q-22a.
  - **Sin números mágicos al proponer.** Un `switch` con `0` y `1` sueltos se rechazó; se nombraron constantes (E-22).
  - **El IDE puede mostrar resaltados viejos de Qodana en la nube**; lo que vale es el reporte del último análisis del PR.
  - **Una rama que salió de otra antes de su arreglo** vuelve a mostrar los hallazgos ya corregidos; se arregla con `merge` de la rama corregida, no con `push --force`.
  - **El orden de inicialización estática es el del texto**: un campo estático que usa otro debe ir después.
  - **Revisar también las sugerencias del IDE sobre el cambio** (como "can be made private"), no solo las del analizador.
  - **Los scripts de búsqueda masiva dan falsos positivos**; cada caso se revisa a mano antes de cambiarlo.
- descartado: apagar reglas en bloque, suprimirlas con atributos o `#pragma`, o aceptar el arreglo automático del IDE sin ver el origen.
- dónde vive: este método; las decisiones que salieron de él van de D-183a a D-194a.
