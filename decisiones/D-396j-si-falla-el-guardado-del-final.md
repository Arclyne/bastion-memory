---
tipo: decision
id: D-396j
fecha: 2027-01-02
autor: jose
estado: vigente
tema: arquitectura
---
# D-396j · Si falla el guardado del final el servidor revisa si quedó guardado
- Jose aprobó el lote 5 del final de la partida (2027-01-02). Es la misma regla de las jugadas ([[D-390j-si-falla-el-guardado-de-una|D-390j]]), ahora también para el final, las ofertas y los rechazos de tablas, los abandonos y las desconexiones.
- porqué: un final que sí se guardaba se volvía a guardar. Con la meta, nadie recibía el resultado; con tablas, abandono o reloj agotado, la partida y el elo contaban dos veces.
- visto en el juego con una copia del servidor que guarda y después falla, y comprobado con una base real en una instancia temporal de LocalDB.
- límites: si el servidor se reinicia con un final pendiente, se pierde, como antes ([[D-117a-el-cierre-que-falla-se-reintenta|D-117a]]); si tampoco se puede leer, una oferta o una salida se da por no guardada.
- dónde vive: el PR Arclyne/bastion#132, fusionado el 2027-01-02 (commit de la rama `match-end-save-check`). Detalle en `bastion2.0/context/revision-final-partida/07-lote-5-codigo.md`.
