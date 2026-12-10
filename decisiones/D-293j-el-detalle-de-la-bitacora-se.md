---
tipo: decision
id: D-293j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: construir
---
# D-293j · El detalle de la bitácora se busca en toda la cadena de excepciones
- sobre: [[T-97j-quitar-de-la-bitacora-la-estructura|T-97j]] (lote 3) y [[D-292j-el-renderizador-de-la-bitacora-vive|D-292j]].
- Jose decidió (2026-12-09): a «¿Corrijo la biblioteca para que busque el detalle en toda la cadena?» respondió «Sí, corrige».
  - `SafeExceptionRenderer` le pide el detalle al formateador por cada excepción de la cadena, de afuera hacia adentro, y usa el primero que no esté vacío (`FindDetail`). Antes solo se lo pedía a la causa raíz.
  - el formateador del servidor (`DescribeSqlError`) no cambia.
- porqué: en la prueba del lote 3, con las tablas `Room` y `Account` bloqueadas, la `SqlException` de tiempo agotado traía dentro una `Win32Exception` y la entrada salía sin `SqlError` (`Failure=Sql; Cause=Win32`). La de servidor de base de datos detenido trae lo mismo. Con el cambio sale `SqlError=-2`. Recorrer la cadena en la clase evita repetir ese recorrido en el servidor y en el cliente (estándar 4.4.1).
- Claude eligió (sin aprobar), tras la revisión contra el estándar: `FirstOrDefault` con valor por defecto en lugar de `Where` + `DefaultIfEmpty` + `First`; dos pruebas nuevas, una para el detalle arriba de la causa raíz y otra que fija que gana el detalle más externo.
- descartado: pasarle al formateador la excepción completa y que cada `Program` recorra la cadena (repite código); dejarlo como estaba (se pierde el número justo en tiempo agotado y servidor caído).
- dónde vive: rama local `safe-logging` en `bastion2.0/wt-bitacora`, en su propio commit, antes del del lote 3, los dos con OK de José; la rama está en el PR #90 de Arclyne/bastion; documento `context/revision-bitacora/propuesta-bitacora.md`.
