---
tipo: decision
id: D-286j
fecha: 2026-12-09
autor: jose
estado: reemplazada en parte por D-291j
tema: construir
---
# D-286j · La bitácora ligera queda aprobada sin la máquina virtual
- sobre: [[T-97j-quitar-de-la-bitacora-la-estructura|T-97j]] (cuarta versión de `context/revision-bitacora/propuesta-bitacora.md`) y [[Q-24j-el-layout-de-la-bitacora-puede|Q-24j]].
- José decidió (2026-12-09, a la pregunta «¿Apruebas la versión ligera con la línea de Optimize?»): «Sí, empieza, ignora de momento la implementacion a la maquina virtual».
- qué queda aprobado: la versión ligera (dos clases en `Bastion.Logging`, `Origin` como `área/método` sacado de la pila, detalle de SQL Server y de red en cada `Program`, filtro de las bitácoras de terceros y las 25 llamadas con datos del jugador) y la línea `<Optimize>false</Optimize>` en `Directory.Build.props`; se aplica en los 5 lotes del documento, uno por uno, cada uno con su prueba en el juego y su OK antes del commit.
- qué queda fuera por ahora: lo de la máquina virtual: publicar y probar el servidor en Release allá (prueba extra del lote 2), la carpeta protegida de la bitácora en la máquina virtual y su retención (pregunta 4 del documento).
- porqué: la bitácora de hoy guarda la pila completa, el nombre completo de cada clase y el SQL de EF Core; con eso, quien llegue a los archivos ve cómo está hecho el juego.
- Claude eligió (sin aprobar): un solo worktree `bastion2.0/wt-bitacora` con la rama `safe-logging` para los 5 lotes, un commit por lote, en lugar de un worktree por lote (los lotes 3 y 4 necesitan el 2). La prueba en el juego corre su propio servidor en el puerto 8001 con luis_quo y sofia_salto, para no chocar con la sesión de desconexiones (puerto 8000, pedro_peon y marta_muros).
- siguen abiertas antes de sus lotes: proyecto nuevo o clases copiadas (pregunta 2, lote 2), área o nombre del logger (Q-24j, lotes 3 y 4, con Angel) y la IP (pregunta 3, lote 5).
- reemplazada en parte por: [[D-291j-la-bitacora-escribe-el-nombre-corto|D-291j]] (2026-12-09): una sola clase nueva, `%logger{1}` en lugar del área y `Origin` como `clase/método`; lo demás sigue.
- dónde vive: rama local `safe-logging` en `bastion2.0/wt-bitacora`, cortada de la rama principal de GitHub del 2026-12-09; subida a petición de José en el PR #90 de Arclyne/bastion.
