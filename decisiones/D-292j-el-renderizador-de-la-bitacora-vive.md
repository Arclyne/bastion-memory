---
tipo: decision
id: D-292j
fecha: 2026-12-09
autor: jose
estado: vigente
tema: construir
---
# D-292j · El renderizador de la bitácora vive en su propia biblioteca, como el dominio
- sobre: [[T-97j-quitar-de-la-bitacora-la-estructura|T-97j]] (pregunta 2 del documento, lote 2) y [[D-291j-la-bitacora-escribe-el-nombre-corto|D-291j]].
- Jose decidió (2026-12-09): preguntó «se puede comvertir en un dll? como el dominio para que ocupe por referencia?»; a «¿Preparo el lote 2 con la clase en su propia biblioteca, como el dominio?» respondió «Sí, prepara el lote 2».
  - `src/Bastion.Logging` es un proyecto de biblioteca que solo depende de log4net; genera `Bastion.Logging.dll`, y el Host y el cliente lo usan con `ProjectReference`, igual que el dominio.
  - sus pruebas van en `tests/Bastion.Logging.Tests`; los dos proyectos entran en `Bastion.slnx`.
  - el lote 2 lleva también `<Optimize>false</Optimize>` en `Directory.Build.props` (D-286j) y no conecta nada todavía (eso es de los lotes 3 y 4).
- porqué: es la única forma de compartir la clase entre servidor y cliente sin repetirla (estándar 4.4.1, DRY) y sin mezclar la bitácora con los contratos de red ni dar dependencias al dominio.
- descartado: copiar la clase en el Host y en el cliente (repite código y pruebas); ponerla en `Bastion.Contracts` (`netstandard2.0`, mezcla bitácora con contratos); un DLL ya compilado dentro del repositorio (binario que se desfasa del código); un paquete NuGet propio (sobra dentro de una sola solución).
- dónde vive: rama local `safe-logging` en `bastion2.0/wt-bitacora` (lote 2, con commit por OK de José), en el PR #90 de Arclyne/bastion; documento `context/revision-bitacora/propuesta-bitacora.md`, pregunta 2.
