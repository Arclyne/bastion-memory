---
tipo: decision
id: D-291j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: construir
---
# D-291j · La bitácora escribe el nombre corto de la clase y lleva una sola clase nueva
- sobre: [[T-97j-quitar-de-la-bitacora-la-estructura|T-97j]], [[D-286j-la-bitacora-ligera-queda-aprobada-sin|D-286j]] (la cambia en parte) y [[Q-24j-el-layout-de-la-bitacora-puede|Q-24j]] (opción b).
- Jose decidió (2026-12-09): primero preguntó «es necesario crear clases nuevas, no es mas que suficiente modificar los texto directamente del logger donde se armen?»; a «¿Quito la clase del área y dejo solo la de la excepción?» respondió «Sí, una clase».
  - los dos `log4net.config` usan `%logger{1}` (solo el nombre corto de la clase) en lugar de `%logger`; no hay clase para el área.
  - el `Origin` escribe `clase/método` (`LoginViewModel/RequestSession > AccountClient/LogIn`), sin capa, espacio de nombres, archivo ni línea.
  - queda una sola clase nueva, el renderizador de excepciones; sus pruebas bajan a una clase con 9 casos.
- porqué: el nombre corto lo da log4net sin código. La clase de la excepción no se puede cambiar por texto: log4net imprime la excepción completa con su pila aunque el patrón no tenga `%exception` (probado con log4net 3.4.0), y dejar de pasarla en las 308 llamadas rompe E-87 (11.3.1), pierde el origen y deja la pila completa en cualquier llamada olvidada o de CoreWCF.
- Claude eligió (sin aprobar): para nombrar la clase de cada paso, el renderizador sube desde las clases que hace el compilador (`<StartMatch>d__5`, `<>c`) hasta la clase real y quita la marca de genéricos (`NewContextRunner`). Probado fuera del repositorio: 9 pruebas pasan, fallan las 9 con dos fallas a propósito, y el programa de escenarios no mostró espacios de nombres, rutas, líneas ni mensajes. Q-24j sigue abierta solo para que Angel la vea; no se trata como bloqueo de los lotes 3 y 4 salvo que José diga otra cosa.
- descartado: `%area` con su clase propia (la versión aprobada antes); cambiar solo los textos sin clases; `GetLogger("Rooms")` en las 126 declaraciones.
- sigue abierta: dónde vive la clase (pregunta 2 del documento: proyecto nuevo, copia en cada aplicación o dentro de los contratos).
- dónde vive: `context/revision-bitacora/propuesta-bitacora.md`, secciones 3.1, 3.3, 3.9, 6 y 7; todavía nada en el repositorio (entra en el lote 2).
